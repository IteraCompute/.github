# IteraCompute

[English](https://github.com/IteraCompute) · **简体中文** · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

IteraCompute 为开放权重的 AI 模型提供推理基础设施。开发者可以通过一个兼容 OpenAI 的 API 调用 Qwen、DeepSeek、Kimi 等模型。需要专属算力的团队，也可以委托我们根据业务负载评估模型、调优推理引擎并完成部署。

[比较模型与价格](https://iteracompute.com/zh/models/) · [阅读 API 文档](https://iteracompute.com/zh/docs/)

## 使用我们的开发工具

- [migration-kit](https://github.com/IteraCompute/migration-kit) — 用 Python 或 TypeScript 发起第一次请求，再试试[文本摘要](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer)和 [OpenCode 示例](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode)。
- [Agent Connect](https://github.com/IteraCompute/agent-connect) — 在本机把 Claude Code、Codex 等编程工具连接到所选模型 API。
- [pricing](https://github.com/IteraCompute/pricing) — 在命令行查看模型 ID 和公开价格。

API 地址 `https://api.iteracompute.com/v1`

[示例验证记录](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) · [创建 API 密钥](https://platform.iteracompute.com/api-keys) · [使用资格与限额](https://iteracompute.com/zh/free/) · [工具集成](https://iteracompute.com/integrations/)

## 模型权重与部署

- [Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4) — 我们维护部署指南，并按上游许可证分发原始模型权重。
- [Qwen4-27B NVFP4](https://github.com/IteraCompute/qwen4-27b-nvfp4) — 我们正在为 Qwen4-27B 准备量化流程，仓库提供相关工具和文档。

## 上游贡献

我们也向其他团队维护的开源项目提交集成代码和文档。 [Vercel AI SDK](https://github.com/vercel/ai/pull/23439) · [LiteLLM](https://github.com/BerriAI/litellm/pull/46837) · [Hugging Face JS](https://github.com/huggingface/huggingface.js/pull/2440)
