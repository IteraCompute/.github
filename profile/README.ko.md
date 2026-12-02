<div align="center">

# IteraCompute

**오픈 웨이트 AI 모델 추론 인프라 & 보안 감사 Agent 생태계**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · **한국어** · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![모델과 요금](https://img.shields.io/badge/%EB%AA%A8%EB%8D%B8%EA%B3%BC_%EC%9A%94%EA%B8%88-iteracompute.com-2563EB?style=for-the-badge)](https://iteracompute.com/ko/models/)
[![API 문서](https://img.shields.io/badge/API_%EB%AC%B8%EC%84%9C-OpenAI_%ED%98%B8%ED%99%98-0F172A?style=for-the-badge)](https://iteracompute.com/ko/docs.html)
[![API 키 만들기](https://img.shields.io/badge/API_%ED%82%A4_%EB%A7%8C%EB%93%A4%EA%B8%B0-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Agent Skills & MCP 허브](https://img.shields.io/badge/Agent_Skills_%26_MCP-650%2B_%EB%B3%B4%EC%95%88%EA%B0%90%EC%82%AC-7C3AED?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ko.md)

</div>

---

IteraCompute는 가중치가 공개된 AI 모델의 추론 인프라를 운영합니다. 하나의 OpenAI 호환 API로 **Qwen**, **DeepSeek**, **Kimi** 등 다양한 오픈 웨이트 모델을 호출할 수 있으며, 전용 연산 자원이 필요한 팀에는 워크로드에 맞춘 모델 평가, 추론 엔진 튜닝, 전용 배포를 지원합니다.

### ⚡ 빠른 시작 (OpenAI 호환 API)

엔드포인트: `https://api.iteracompute.com/v1`

```bash
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<MODEL_ID>","messages":[{"role":"user","content":"Hello from IteraCompute"}]}'
```

[모델과 요금 비교](https://iteracompute.com/ko/models/) · [API 키 만들기](https://platform.iteracompute.com/api-keys) · [API 문서 보기](https://iteracompute.com/ko/docs.html) · [이용 조건과 한도](https://iteracompute.com/ko/free/) · [연동 가이드](https://iteracompute.com/integrations/)

---

### 🧩 오픈소스 생태계 및 개발 도구

| 저장소 | 설명 | 주요 특징 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ko.md)** | **보안 감사를 통과한 650+ AI Agent Skills & MCP 서버 디렉터리**(영상 제작, 디자인, 코딩, 브라우저, DB, DevOps, 보안, 금융 등 70+ 세부 분야, 매일 업데이트). | 정적 검사 + AI 라인별 감사 · 4개 언어 · 자유로운 다운로드/Issue/PR |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | 로컬 환경에서 Claude Code, Codex 같은 코딩 도구를 원하는 모델 API에 연결하는 오픈소스 커넥터. | IteraCompute 기본 지원 · 모든 프로바이더 호환 |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python, TypeScript 및 OpenCode 시작 예제 모음. | [텍스트 요약](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [검증 기록](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | 명령줄에서 공개 모델 ID와 요금 메타데이터를 즉시 조회. | 경량 Python CLI |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | IteraBot 공식 Windows x64 설치 파일 및 인앱 업데이트 배포 채널. | 공식 데스크톱 배포 |

---

### 🧠 모델 가중치, 양자화 및 전용 추론

- **[Qwen3.8-27B NVFP4 · Deployment Edition](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — 배포 가이드를 유지 관리하며 원본 체크포인트를 업스트림 라이선스에 따라 Hugging Face에서 제공합니다.
- **[qwen4-27b-nvfp4](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — Qwen4-27B를 위한 커뮤니티 NVFP4 양자화 툴킷과 문서입니다.

---

### 🤝 업스트림 오픈소스 기여

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-000000?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-1D4ED8?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
