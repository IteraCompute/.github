<div align="center">

<p align="center">
  <a href="https://iteracompute.com/ja/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg">
      <img alt="IteraCompute" src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg" width="280">
    </picture>
  </a>
</p>

**オープンウェイト AI 推論基盤 · IteraBot デスクトップ AI アシスタント · セキュリティ監査済み Agent エコシステム**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · **日本語** · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![モデルと料金](https://img.shields.io/badge/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%96%99%E9%87%91-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/ja/models/)
[![API ドキュメント](https://img.shields.io/badge/API_%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88-OpenAI_%E4%BA%92%E6%8F%9B-090D16?style=for-the-badge)](https://iteracompute.com/ja/docs.html)
[![API キー作成](https://img.shields.io/badge/API_%E3%82%AD%E3%83%BC%E4%BD%9C%E6%88%90-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP ハブ](https://img.shields.io/badge/Skills_%26_MCP-707%2B_%E7%9B%A3%E6%9F%BB%E6%B8%88%E3%81%BF-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ja.md)

</div>

---

### 🌐 プロダクト構成

| プロダクト | 役割 | リンク |
| --- | --- | --- |
| **IteraCompute** | **DeepSeek・GLM・Kimi・Qwen** などのオープンウェイトモデルを単一の OpenAI 互換 API で提供する推論基盤（Auto ルーティング・専用 GPU クラスター対応）。 | [モデル一覧](https://iteracompute.com/ja/models/) · [料金](https://iteracompute.com/ja/pricing/) · [Auto](https://iteracompute.com/ja/auto/) · [API ドキュメント](https://iteracompute.com/ja/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **デスクトップ AI アシスタント** — 並列ワーカー、承認フロー、ローカルメモリ、MCP / Skill ネイティブ連携を備えたローカルファースト作業環境。 | [公式リリース・インストーラ](https://github.com/IteraCompute/IteraBot-Releases) |

---

### ⚡ クイックスタート（OpenAI 互換 API & 監査済み Skills）

```bash
# OpenAI 互換 API（https://api.iteracompute.com/v1）
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"Hello from IteraCompute"}]}'

# セキュリティ監査済み Skill を1コマンド導入（707+ 監査済み・115件の脅威をブロック）
npx skills add IteraCompute/agent-skills-mcp --skill planning-with-files
```

---

### 🧩 オープンソース・開発ツール

| リポジトリ | 概要 | 特長 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ja.md)** | **707+ 件の監査済み AI Agent Skills & MCP サーバーカタログ**（80+ 細分類、毎日更新）。 | 静的検査＋AI 逐行監査 · `115` 件の脅威をブロック · SHA-256 CLI · 4言語対応 |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Claude Code や Codex を手元のマシンから任意のモデル API へ接続。 | IteraCompute 標準対応・マルチプロバイダ互換 |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | **IteraBot** 公式デスクトップインストーラおよびアプリ内更新配布。 | 公式デスクトップ配布チャネル |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python / TypeScript / OpenCode スターターサンプル集。 | [要約](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [検証記録](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | コマンドラインで最新モデル ID と公開料金メタデータを確認。 | 軽量 Python CLI |

---

### 🧠 量子化・ポストトレーニング・専用推論

- **[qwen4-35b-a3b-quant](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** — `Qwen/Qwen4-35B-A3B` 向け再現可能な NVFP4 & MXFP4 量子化ツールキット、Colab H100 ノートブックおよび検証スイート。
- **[iteracoder-4b-adaptive](https://github.com/IteraCompute/iteracoder-4b-adaptive)** — `Qwen3.5-4B` 向け適応思考 SWE/コーディング後学習（`LoRA SFT + ORPO`）、VLM/MTP マージ、36タスク評価 & NVFP4/MXFP4 パイプライン。
- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — Hugging Face 上のデプロイガイドおよびチェックポイント配布。
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — `Qwen4-27B` 向けコミュニティ NVFP4 量子化ツールキット。

---

### 🤝 上流オープンソースへの貢献

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
