<div align="center">

# IteraCompute

**Infraestructura de inferencia para modelos de IA de pesos abiertos y ecosistema de agentes auditado**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · **Español** · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![Modelos y Precios](https://img.shields.io/badge/Modelos_y_Precios-iteracompute.com-2563EB?style=for-the-badge)](https://iteracompute.com/es/models/)
[![Documentación API](https://img.shields.io/badge/Docs_API-Compatible_OpenAI-0F172A?style=for-the-badge)](https://iteracompute.com/es/docs.html)
[![Crear clave API](https://img.shields.io/badge/Crear_Clave_API-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP Hub](https://img.shields.io/badge/Agent_Skills_%26_MCP-650%2B_Auditados-7C3AED?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp)

</div>

---

IteraCompute opera infraestructura de inferencia para modelos de IA de pesos abiertos. Accede a **Qwen**, **DeepSeek**, **Kimi** y otros modelos a través de una única API compatible con OpenAI, o trabaja con nuestro equipo en capacidad dedicada, evaluación de modelos, optimización del motor de inferencia y despliegue a medida.

### ⚡ Inicio rápido (API compatible con OpenAI)

Punto de acceso: `https://api.iteracompute.com/v1`

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"Hola desde IteraCompute"}]}'
```

[Comparar modelos y precios](https://iteracompute.com/es/models/) · [Crear una clave de API](https://platform.iteracompute.com/api-keys) · [Consultar la documentación de la API](https://iteracompute.com/es/docs.html) · [Condiciones y límites de acceso](https://iteracompute.com/es/free/) · [Integraciones](https://iteracompute.com/integrations/)

---

### 🧩 Ecosistema Open-Source y herramientas para desarrolladores

| Repositorio | Descripción | Destacados |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp)** | **Directorio auditado de 650+ AI Agent Skills y servidores MCP**, actualizado a diario en 70+ categorías especializadas (vídeo, diseño, programación, navegador, bases de datos, DevOps, seguridad, finanzas). | Escaneo estático + auditoría IA línea por línea · 4 idiomas · Issues y PRs abiertos |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Conector open-source para vincular herramientas como Claude Code y Codex a la API de tu elección desde tu propio equipo. | IteraCompute por defecto · interoperable con cualquier proveedor |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Ejemplos iniciales en Python, TypeScript y OpenCode para la API de IteraCompute. | [Resumen](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [Pruebas](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | Consulta identificadores de modelo y precios publicados desde la línea de comandos. | CLI ligero en Python |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | Instaladores oficiales de Windows x64 y actualizaciones integradas de IteraBot. | Canal oficial de distribución |

---

### 🧠 Pesos de modelos y despliegue

- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Mantenemos la guía de despliegue y distribuimos los pesos originales bajo sus licencias de origen.
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Herramientas y documentación en preparación para la cuantización NVFP4 de Qwen4-27B.

---

### 🤝 Contribuciones a otros proyectos

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-000000?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-1D4ED8?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
