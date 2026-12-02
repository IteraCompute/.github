<div align="center">

# IteraCompute

**Infraestrutura de inferência para modelos de IA de pesos abertos e ecossistema de agentes auditado**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · **Português**

[![Modelos e Preços](https://img.shields.io/badge/Modelos_e_Pre%C3%A7os-iteracompute.com-2563EB?style=for-the-badge)](https://iteracompute.com/pt/models/)
[![Documentação API](https://img.shields.io/badge/Docs_API-Compat%C3%ADvel_OpenAI-0F172A?style=for-the-badge)](https://iteracompute.com/pt/docs.html)
[![Criar chave API](https://img.shields.io/badge/Criar_Chave_API-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Agent_Skills_%26_MCP-650%2B_Auditados-7C3AED?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

A IteraCompute opera infraestrutura de inferência para modelos de IA com pesos abertos. Com uma única API compatível com a da OpenAI, você pode usar **Qwen**, **DeepSeek**, **Kimi** e outros modelos — ou contar com nossa equipe para capacidade dedicada, avaliação de modelos, ajuste de inferência e implantação sob medida.

### ⚡ Início rápido (API compatível com OpenAI)

Endpoint: `https://api.iteracompute.com/v1`

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"Olá da IteraCompute"}]}'
```

[Comparar modelos e preços](https://iteracompute.com/pt/models/) · [Criar uma chave de API](https://platform.iteracompute.com/api-keys) · [Consultar a documentação da API](https://iteracompute.com/pt/docs.html) · [Condições e limites de acesso](https://iteracompute.com/pt/free/) · [Integrações](https://iteracompute.com/integrations/)

---

### 🧩 Ecossistema Open-Source e ferramentas de desenvolvimento

| Repositório | O que faz | Destaques |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Diretório auditado de 650+ AI Agent Skills e servidores MCP**, atualizado diariamente em 70+ domínios detalhados (vídeo, design, código, navegador, bancos de dados, DevOps, segurança, finanças). | Varredura estática + auditoria IA linha a linha · 4 idiomas · Issues e PRs abertos |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Conector open-source para ligar ferramentas como Claude Code e Codex à API de modelo de sua escolha no seu próprio computador. | IteraCompute por padrão · interoperável com qualquer provedor |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Exemplos iniciais em Python, TypeScript e OpenCode para a API da IteraCompute. | [Resumo](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [Verificação](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Consulte os IDs dos modelos e os preços publicados diretamente pela linha de comando. | CLI leve em Python |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Instaladores oficiais Windows x64 e atualizações no aplicativo do IteraBot. | Canal oficial de distribuição |

---

### 🧠 Pesos de modelos e implantação

- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Mantemos o guia de implantação e distribuímos os pesos originais de acordo com as licenças do projeto de origem.
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Ferramentas e documentação em preparação para a quantização NVFP4 do Qwen4-27B.

---

### 🤝 Contribuições para outros projetos

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-000000?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-1D4ED8?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
