# IteraCompute

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · **日本語** · [한국어](https://github.com/IteraCompute/.github/blob/main/profile/README.ko.md) · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

IteraCompute は、重みが公開されている AI モデルの推論基盤を運用しています。開発者は OpenAI 互換の API を通じて、Qwen、DeepSeek、Kimi などのモデルを呼び出せます。専用の計算資源が必要なチームには、用途に応じたモデル評価、推論エンジンの調整、デプロイを提供しています。

[モデルと料金を比較](https://iteracompute.com/ja/models/) · [API ドキュメントを読む](https://iteracompute.com/ja/docs.html)

## 開発ツール

- [migration-kit](https://github.com/IteraCompute/migration-kit) — Python または TypeScript で最初のリクエストを送り、[文章要約](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer)や [OpenCode のサンプル](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode)を試せます。
- [Agent Connect](https://github.com/IteraCompute/agent-connect) — 手元のマシンで Claude Code や Codex などの開発ツールを、選んだモデルの API に接続できます。
- [pricing](https://github.com/IteraCompute/pricing) — コマンドラインでモデル ID と公開料金を確認できます。

API エンドポイント `https://api.iteracompute.com/v1`

[サンプルの検証記録](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) · [API キーを作成](https://platform.iteracompute.com/api-keys) · [利用条件と上限](https://iteracompute.com/ja/free/) · [連携ガイド](https://iteracompute.com/integrations/)

## モデルの重みとデプロイ

- [Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4) — デプロイガイドを整備し、元のチェックポイントを配布元のライセンスに従って提供しています。
- [Qwen4-27B NVFP4](https://github.com/IteraCompute/qwen4-27b-nvfp4) — Qwen4-27B 向けの量子化手順を準備しています。リポジトリにはツールとドキュメントを公開しています。

## 他のプロジェクトへの貢献

他のチームが管理するプロジェクトにも、連携機能やドキュメントの変更を提案しています。 [Vercel AI SDK](https://github.com/vercel/ai/pull/23439) · [LiteLLM](https://github.com/BerriAI/litellm/pull/46837) · [Hugging Face JS](https://github.com/huggingface/huggingface.js/pull/2440)
