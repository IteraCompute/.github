# IteraCompute

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · **한국어** · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

IteraCompute는 가중치가 공개된 AI 모델의 추론 인프라를 운영합니다. 개발자는 하나의 OpenAI 호환 API로 Qwen, DeepSeek, Kimi 등 여러 모델을 호출할 수 있습니다. 전용 연산 자원이 필요한 팀에는 워크로드에 맞춰 모델 평가, 추론 엔진 최적화, 배포를 지원합니다.

[모델과 요금 비교](https://iteracompute.com/ko/models/) · [API 문서 보기](https://iteracompute.com/ko/docs.html)

## 개발 도구

- [migration-kit](https://github.com/IteraCompute/migration-kit) — Python이나 TypeScript로 첫 요청을 보낸 뒤 [텍스트 요약](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer)과 [OpenCode 예제](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode)를 실행해 볼 수 있습니다.
- [Agent Connect](https://github.com/IteraCompute/agent-connect) — 로컬 환경에서 Claude Code, Codex 같은 코딩 도구를 원하는 모델 API에 연결합니다.
- [pricing](https://github.com/IteraCompute/pricing) — 명령줄에서 모델 ID와 공개 요금을 확인합니다.

API 엔드포인트 `https://api.iteracompute.com/v1`

[예제 검증 기록](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) · [API 키 만들기](https://platform.iteracompute.com/api-keys) · [이용 조건과 한도](https://iteracompute.com/ko/free/) · [연동 가이드](https://iteracompute.com/integrations/)

## 모델 가중치와 배포

- [Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4) — 배포 가이드를 관리하고 원본 체크포인트를 원 프로젝트의 라이선스에 따라 배포합니다.
- [Qwen4-27B NVFP4](https://github.com/IteraCompute/qwen4-27b-nvfp4) — Qwen4-27B용 양자화 절차를 준비하고 있으며, 관련 도구와 문서를 저장소에 공개하고 있습니다.

## 외부 프로젝트 기여

다른 팀이 관리하는 오픈소스 프로젝트에도 연동 기능과 문서 개선을 제안합니다. [Vercel AI SDK](https://github.com/vercel/ai/pull/23439) · [LiteLLM](https://github.com/BerriAI/litellm/pull/46837) · [Hugging Face JS](https://github.com/huggingface/huggingface.js/pull/2440)
