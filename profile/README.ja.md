<div align="center">

# IteraCompute

**オープンウェイト AI モデル推論基盤 & セキュリティ監査済み Agent エコシステム**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · **日本語** · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![モデルと料金](https://img.shields.io/badge/%E3%83%A2%E3%83%87%E3%83%AB%E3%81%A8%E6%96%99%E9%87%91-iteracompute.com-2563EB?style=for-the-badge)](https://iteracompute.com/ja/models/)
[![API ドキュメント](https://img.shields.io/badge/API_%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88-OpenAI_%E4%BA%92%E6%8F%9B-0F172A?style=for-the-badge)](https://iteracompute.com/ja/docs.html)
[![API キー作成](https://img.shields.io/badge/API_%E3%82%AD%E3%83%BC%E4%BD%9C%E6%88%90-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP ハブ](https://img.shields.io/badge/Agent_Skills_%26_MCP-650%2B_%E7%9B%A3%E6%9F%BB%E6%B8%88%E3%81%BF-7C3AED?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ja.md)

</div>

---

IteraCompute は、重みが公開されている AI モデルの推論基盤を運用しています。単一の OpenAI 互換 API から **Qwen**、**DeepSeek**、**Kimi** などのモデルを呼び出せるほか、専用計算資源を必要とするチーム向けにモデル評価・推論エンジン最適化・デプロイ支援を提供しています。

### ⚡ クイックスタート（OpenAI 互換 API）

エンドポイント：`https://api.iteracompute.com/v1`

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"Hello from IteraCompute"}]}'
```

[モデルと料金を比較](https://iteracompute.com/ja/models/) · [API キーを作成](https://platform.iteracompute.com/api-keys) · [API ドキュメントを読む](https://iteracompute.com/ja/docs.html) · [利用条件と上限](https://iteracompute.com/ja/free/) · [連携ガイド](https://iteracompute.com/integrations/)

---

### 🧩 オープンソース・開発ツール

| リポジトリ | 概要 | 特長 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ja.md)** | **セキュリティ監査済み 650+ 件の AI Agent Skills & MCP サーバーカタログ**（動画制作・デザイン・開発・ブラウザ・DB・DevOps・セキュリティ・金融など 70+ 細分類、毎日更新）。 | 静的検査＋AI 逐行監査 · 4言語対応 · Issue/PR 歓迎 |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | Claude Code や Codex などの開発ツールを手元のマシンから任意のモデル API へ接続。 | IteraCompute 標準対応・マルチプロバイダ互換 |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python / TypeScript / OpenCode のスターターサンプル集。 | [文章要約](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [検証記録](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | コマンドラインで公開モデル ID と料金メタデータを確認。 | 軽量 Python CLI |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | IteraBot の公式 Windows x64 インストーラおよびアプリ内更新配布。 | 公式デスクトップ配布 |

---

### 🧠 モデルの重み・量子化・専用推論

- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — デプロイガイドの整備および上流ライセンスに従ったオリジナルチェックポイント配布。
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Qwen4-27B 向けのコミュニティ NVFP4 量子化ツールおよびドキュメント。

---

### 🤝 他のプロジェクトへの貢献

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-000000?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-1D4ED8?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
