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

**Infraestrutura de inferência open-weight · IteraBot Assistente IA Desktop · Ecossistema de Agentes Auditado**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · **Português**

[![Modelos e Preços](https://img.shields.io/badge/Modelos_e_Pre%C3%A7os-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/pt/models/)
[![Documentação API](https://img.shields.io/badge/Docs_API-Compat%C3%ADvel_OpenAI-090D16?style=for-the-badge)](https://iteracompute.com/pt/docs.html)
[![Criar chave API](https://img.shields.io/badge/Criar_Chave_API-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Skills_%26_MCP-707%2B_Auditados-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

### 🌐 Família de produtos

| Produto | Função | Acessos |
| --- | --- | --- |
| **IteraCompute** | API unificada compatível com OpenAI para modelos de pesos abertos (**DeepSeek**, **GLM**, **Kimi**, **Qwen**), roteamento Auto e clusters GPU dedicados. | [Modelos](https://iteracompute.com/pt/models/) · [Preços](https://iteracompute.com/pt/pricing/) · [Auto](https://iteracompute.com/pt/auto/) · [Docs API](https://iteracompute.com/pt/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **Assistente IA Desktop** — workspace multiagente local-first com workers paralelos, aprovação humana e suporte nativo a MCP e Skills. | [Releases oficiais](https://github.com/IteraCompute/IteraBot-Releases) |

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

### 🧩 Ecossistema Open-Source

| Repositório | O que faz | Destaques |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Diretório auditado de 707+ AI Agent Skills e servidores MCP** em 80+ domínios, atualizado diariamente. | Varredura estática + auditoria IA · `115` ameaças bloqueadas · CLI SHA-256 · 4 idiomas |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Conector open-source para ligar Claude Code e Codex a qualquer API compatível. | IteraCompute por padrão · interoperável |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Instaladores oficiais de desktop e atualizações no aplicativo do **IteraBot**. | Canal oficial |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Modelos iniciais em Python, TypeScript e OpenCode. | [Resumo](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Consulte IDs de modelos e preços diretamente no terminal. | CLI leve em Python |

---

### 🧠 Quantização, pós-treinamento e inferência dedicada

- **[qwen4-35b-a3b-quant](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** — Kit reproduzível de quantização NVFP4 e MXFP4, notebooks H100 no Colab e validação para `Qwen/Qwen4-35B-A3B`.
- **[iteracoder-4b-adaptive](https://github.com/IteraCompute/iteracoder-4b-adaptive)** — Pós-treinamento SWE/código com raciocínio adaptativo (`LoRA SFT + ORPO`), fusão VLM/MTP e pipeline NVFP4/MXFP4 para `Qwen3.5-4B`.
- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Guia de implantação e checkpoint no Hugging Face.
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Fluxo comunitário de quantização NVFP4 para `Qwen4-27B`.

---

### 🤝 Contribuições upstream

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
