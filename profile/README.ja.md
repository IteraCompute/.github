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

**オープンウェイト AI 推論基盤 · IteraBot デスクトップ AI アシスタント · オープンモデル（`IteraCoder` & `NVFP4 / MXFP4`）· 監査済み Agent エコシステム**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · **日本語** · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![モデルと料金](https://img.shields.io/badge/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%96%99%E9%87%91-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/ja/models/)
[![API ドキュメント](https://img.shields.io/badge/API_%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88-OpenAI_%E4%BA%92%E6%8F%9B-090D16?style=for-the-badge)](https://iteracompute.com/ja/docs.html)
[![API キー作成](https://img.shields.io/badge/API_%E3%82%AD%E3%83%BC%E4%BD%9C%E6%88%90-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-30_Open_Models-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/IteraCompute)
[![Agent Skills & MCP ハブ](https://img.shields.io/badge/Skills_%26_MCP-707%2B_%E7%9B%A3%E6%9F%BB%E6%B8%88%E3%81%BF-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ja.md)

</div>

---

### 🌐 プロダクト構成

| プロダクト | 役割 | リンク |
| --- | --- | --- |
| **IteraCompute** | **DeepSeek・GLM・Kimi・Qwen** などのオープンウェイトモデルを単一の OpenAI 互換 API で提供する推論基盤（Auto ルーティング・専用 GPU クラスター対応）。 | [モデル一覧](https://iteracompute.com/ja/models/) · [料金](https://iteracompute.com/ja/pricing/) · [Auto](https://iteracompute.com/ja/auto/) · [API ドキュメント](https://iteracompute.com/ja/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **デスクトップ AI アシスタント** — 並列ワーカー、承認フロー、ローカルメモリ、MCP / Skill ネイティブ連携を備えたローカルファースト作業環境。 | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) · [GitHub 公式リリース](https://github.com/IteraCompute/IteraBot-Releases) |
| **オープンウェイトモデル** | 独自適応思考モデル **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** + 構造検証済み **`NVFP4` & `OCP MXFP4`** チェックポイント **`27` 件**（10+ モデル系列）。 | [Hugging Face Org](https://huggingface.co/IteraCompute) · [IteraCoder コレクション](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [NVFP4 & MXFP4 コレクション](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) |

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

### 🧠 量子化・ポストトレーニング・Hugging Face モデル公開

- **[`iteracoder-4b-adaptive`](https://github.com/IteraCompute/iteracoder-4b-adaptive)** — 適応思考 SWE/コーディング/ツール呼び出し後学習 **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)**（`LoRA SFT + ORPO`、Vision・MTP 完全保持、HF 公開 `10` リポジトリ · [コレクション](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb)）。
- **[`qwen4-35b-a3b-quant`](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** — マルチモデル **`NVFP4` & `OCP MXFP4`** ストリーミング量子化ツールキット、Colab ノートブック & `SHA256SUMS` 検証スイート（`Qwen4-35B-A3B`、`MiniCPM5-15B-A2.5B`、`Lumine2`、`cellgemma-e4b`、`Unlimited-SVG`、`PaddleOCR-VL-1.8`、`prelude-base`、`Nanbeige4.3-3B`、`flung-8b`、`Molmo3-8B` 等 **`27` 件**を公開 · [コレクション](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775)）。
- **[`Qwen3.8-27B-NVFP4`](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — 単一 RTX 5090 向け vLLM デプロイガイドおよび検証済みチェックポイント。
- **[`qwen4-27b-nvfp4`](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — `Qwen4-27B` 向けコミュニティ NVFP4 準備ツールキット（公開済み `Qwen4-35B-A3B` 量子化は `qwen4-35b-a3b-quant` をご利用ください）。

---

### 🧩 オープンソース・開発ツール

| リポジトリ | 概要 | 特長 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ja.md)** | **707+ 件の監査済み AI Agent Skills & MCP サーバーカタログ**（80+ 細分類、毎日更新）。 | 静的検査＋AI 逐行監査 · `115` 件の脅威をブロック · SHA-256 CLI · 4言語対応 |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Claude Code や Codex を手元のマシンから任意のモデル API へ接続。 | IteraCompute 標準対応・マルチプロバイダ互換 |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | **IteraBot** 公式デスクトップインストーラおよびアプリ内更新配布。 | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) + 公式配布チャネル |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python / TypeScript / OpenCode スターターサンプル集。 | [要約](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [検証記録](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | コマンドラインで最新モデル ID と公開料金メタデータを確認。 | 軽量 Python CLI |

---

### 🤝 上流オープンソースへの貢献

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
