<div align="center">

<p align="center">
  <a href="https://iteracompute.com/es/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg">
      <img alt="IteraCompute" src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg" width="280">
    </picture>
  </a>
</p>

**Infraestructura de inferencia open-weight · IteraBot Asistente IA de Escritorio · Modelos Abiertos (`IteraCoder` & `NVFP4 / MXFP4`) · Ecosistema Auditado**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · **Español** · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![Modelos y Precios](https://img.shields.io/badge/Modelos_y_Precios-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/es/models/)
[![Documentación API](https://img.shields.io/badge/Docs_API-Compatible_OpenAI-090D16?style=for-the-badge)](https://iteracompute.com/es/docs.html)
[![Crear clave API](https://img.shields.io/badge/Crear_Clave_API-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-30_Open_Models-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/IteraCompute)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Skills_%26_MCP-707%2B_Auditados-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

### 🌐 Familia de productos

| Producto | Función | Accesos |
| --- | --- | --- |
| **IteraCompute** | API unificada compatible con OpenAI para modelos de pesos abiertos (**DeepSeek**, **GLM**, **Kimi**, **Qwen**), enrutamiento Auto y clústeres GPU dedicados. | [Modelos](https://iteracompute.com/es/models/) · [Precios](https://iteracompute.com/es/pricing/) · [Auto](https://iteracompute.com/es/auto/) · [Docs API](https://iteracompute.com/es/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **Asistente IA de escritorio** — espacio de trabajo multiagente local-first con tareas paralelas, aprobación humana y soporte nativo para MCP y Skills. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) · [Lanzamientos en GitHub](https://github.com/IteraCompute/IteraBot-Releases) |
| **Modelos Open-Weight** | Familia propia de razonamiento adaptativo **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** + **`27`** checkpoints **`NVFP4` & `OCP MXFP4`** verificados en Hugging Face. | [Hugging Face Org](https://huggingface.co/IteraCompute) · [Colección IteraCoder](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [Colección NVFP4 & MXFP4](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) |

---

### ⚡ Inicio rápido

```bash
# API compatible con OpenAI (https://api.iteracompute.com/v1)
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"Hola desde IteraCompute"}]}'

# Instalar un Skill auditado en una línea (707+ auditados · 115 amenazas bloqueadas)
npx skills add IteraCompute/agent-skills-mcp --skill planning-with-files
```

---

### 🧠 Cuantización, post-entrenamiento y modelos en Hugging Face

- **[`iteracoder-4b-adaptive`](https://github.com/IteraCompute/iteracoder-4b-adaptive)** — Familia **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** con `LoRA SFT + ORPO`, preservación bit-a-bit de Vision/MTP y `10` repositorios públicos en Hugging Face ([Colección](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb)).
- **[`qwen4-35b-a3b-quant`](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** — Kit multimodelo de cuantización streaming **`NVFP4` & `OCP MXFP4`**, notebooks de Colab y validador `SHA256SUMS` que impulsa **`27`** checkpoints públicos (`Qwen4-35B-A3B`, `MiniCPM5-15B-A2.5B`, `Lumine2`, `cellgemma-e4b`, `Unlimited-SVG`, `PaddleOCR-VL-1.8`, `prelude-base`, `Nanbeige4.3-3B`, `flung-8b`, `Molmo3-8B` y `IteraCoder` · [Colección](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775)).
- **[`Qwen3.8-27B-NVFP4`](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Guía de despliegue vLLM para RTX 5090 y checkpoint verificado en Hugging Face.
- **[`qwen4-27b-nvfp4`](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Flujo comunitario de preparación NVFP4 para un futuro `Qwen4-27B` (para `Qwen4-35B-A3B` ya publicado, usa `qwen4-35b-a3b-quant`).

---

### 🧩 Ecosistema Open-Source

| Repositorio | Descripción | Destacados |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Directorio auditado de 707+ AI Agent Skills y servidores MCP** en 80+ dominios, actualizado a diario. | Escaneo estático + auditoría IA · `115` amenazas bloqueadas · CLI SHA-256 · 4 idiomas |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Conector open-source para vincular Claude Code y Codex a cualquier API compatible. | IteraCompute por defecto · interoperable |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Instaladores oficiales de escritorio y actualizaciones integradas de **IteraBot**. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) + canal oficial |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Plantillas iniciales en Python, TypeScript y OpenCode. | [Resumen](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Consulta modelos y precios desde la terminal. | CLI ligero en Python |

---

### 🤝 Contribuciones upstream

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
