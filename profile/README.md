# IteraCompute

**English** · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

IteraCompute runs inference infrastructure for open-weight AI models. Developers can call Qwen, DeepSeek, Kimi and other models through one OpenAI-compatible API. For teams that need dedicated capacity, we evaluate models, tune inference engines and deploy them for the team’s workload.

[Compare models and prices](https://iteracompute.com/models/) · [Read the API docs](https://iteracompute.com/docs.html)

## Build with our tools

- [migration-kit](https://github.com/IteraCompute/migration-kit) — Run a first request in Python or TypeScript, then try the [text summarizer](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) or the [OpenCode example](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode).
- [Agent Connect](https://github.com/IteraCompute/agent-connect/blob/main/README.en.md) — Connect coding tools such as Claude Code and Codex to a model API from your own machine.
- [pricing](https://github.com/IteraCompute/pricing) — Inspect model IDs and published pricing from the command line.

API endpoint `https://api.iteracompute.com/v1`

[Example validation](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) · [Create an API key](https://platform.iteracompute.com/api-keys) · [Access and limits](https://iteracompute.com/free/) · [Integrations](https://iteracompute.com/integrations/)

## Model weights and deployment

- [Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4) — We maintain the deployment guide and distribute the original checkpoint under its upstream licenses.
- [Qwen4-27B NVFP4](https://github.com/IteraCompute/qwen4-27b-nvfp4) — We are preparing a quantization workflow for Qwen4-27B. The repository contains tooling and documentation.

## Upstream contributions

We also contribute integrations and documentation to projects maintained by other teams. [Vercel AI SDK](https://github.com/vercel/ai/pull/23439) · [LiteLLM](https://github.com/BerriAI/litellm/pull/46837) · [Hugging Face JS](https://github.com/huggingface/huggingface.js/pull/2440)
