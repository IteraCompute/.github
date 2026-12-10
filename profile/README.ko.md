<div align="center">

<p align="center">
  <a href="https://iteracompute.com/ko/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg">
      <img alt="IteraCompute" src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iteracompute-wordmark-light.svg" width="280">
    </picture>
  </a>
</p>

**오픈 웨이트 AI 추론 인프라 · IteraBot 데스크톱 AI 어시스턴트 · 오픈 모델 (`IteraCoder` & `NVFP4 / MXFP4`) · 보안 감사 Agent 생태계**

[English](https://github.com/IteraCompute) · [简体中文](https://github.com/IteraCompute/.github/blob/main/profile/README.zh-CN.md) · [日本語](https://github.com/IteraCompute/.github/blob/main/profile/README.ja.md) · **한국어** · [Español](https://github.com/IteraCompute/.github/blob/main/profile/README.es.md) · [Português](https://github.com/IteraCompute/.github/blob/main/profile/README.pt.md)

[![모델과 요금](https://img.shields.io/badge/%EB%AA%A8%EB%8D%B8%EA%B3%BC_%EC%9A%94%EA%B8%88-iteracompute.com-087DFF?style=for-the-badge)](https://iteracompute.com/ko/models/)
[![API 문서](https://img.shields.io/badge/API_%EB%AC%B8%EC%84%9C-OpenAI_%ED%98%B8%ED%99%98-090D16?style=for-the-badge)](https://iteracompute.com/ko/docs.html)
[![API 키 만들기](https://img.shields.io/badge/API_%ED%82%A4_%EB%A7%8C%EB%93%A4%EA%B8%B0-Platform-10B981?style=for-the-badge)](https://platform.iteracompute.com/api-keys)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-30_Open_Models-F59E0B?style=for-the-badge&logo=huggingface&logoColor=white)](https://huggingface.co/IteraCompute)
[![Agent Skills & MCP 허브](https://img.shields.io/badge/Skills_%26_MCP-707%2B_%EB%B3%B4%EC%95%88%EA%B0%90%EC%82%AC-6366F1?style=for-the-badge)](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ko.md)

</div>

---

### 🌐 제품군

| 제품 | 역할 | 바로가기 |
| --- | --- | --- |
| **IteraCompute** | **DeepSeek, GLM, Kimi, Qwen** 등 오픈 웨이트 모델을 단일 OpenAI 호환 API로 제공하는 추론 인프라 (Auto 라우팅·전용 GPU 클러스터 지원). | [모델](https://iteracompute.com/ko/models/) · [요금](https://iteracompute.com/ko/pricing/) · [Auto](https://iteracompute.com/ko/auto/) · [API 문서](https://iteracompute.com/ko/docs.html) |
| <img src="https://raw.githubusercontent.com/IteraCompute/.github/main/assets/brand/iterabot-app-icon.svg" width="22" align="absmiddle" alt="IteraBot" /> **IteraBot** | **데스크톱 AI 어시스턴트** — 병렬 워커, 인라인 승인, 로컬 메모리 및 네이티브 MCP/Skill 연동을 갖춘 로컬 우선 멀티 에이전트 워크스페이스. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) · [GitHub 공식 릴리스](https://github.com/IteraCompute/IteraBot-Releases) |
| **오픈 웨이트 모델** | 자체 적응형 사고 모델 **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** + 10+ 아키텍처 대상 구조 검증 **`NVFP4` & `OCP MXFP4`** 체크포인트 **`27`종**. | [Hugging Face Org](https://huggingface.co/IteraCompute) · [IteraCoder 컬렉션](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb) · [NVFP4 & MXFP4 컬렉션](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775) |

---

### ⚡ 빠른 시작 (OpenAI 호환 API & 보안 감사 Skills)

```bash
# OpenAI 호환 API (https://api.iteracompute.com/v1)
curl https://api.iteracompute.com/v1/chat/completions \
  -H "Authorization: Bearer $ITERACOMPUTE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"Hello from IteraCompute"}]}'

# 보안 감사를 통과한 Skill 1줄 설치 (707+ 감사 완료 · 115건 위협 차단)
npx skills add IteraCompute/agent-skills-mcp --skill planning-with-files
```

---

### 🧠 양자화, 포스트 트레이닝 및 Hugging Face 모델

- **[`iteracoder-4b-adaptive`](https://github.com/IteraCompute/iteracoder-4b-adaptive)** — 적응형 사고 SWE·코딩·도구 사용 포스트 트레이닝 **`IteraCoder-Adaptive` (`0.8B / 2B / 4B`)** (`LoRA SFT + ORPO`, Vision/MTP 무손실 보존, HF 공개 `10`개 저장소 · [컬렉션](https://huggingface.co/collections/IteraCompute/iteracoder-adaptive-release-family-08b-2b-4b-6b18fca94c0b2c3f98c28deb)).
- **[`qwen4-35b-a3b-quant`](https://github.com/IteraCompute/qwen4-35b-a3b-quant)** — 멀티모델 **`NVFP4` & `OCP MXFP4`** 스트리밍 양자화 툴킷, Colab 노트북 및 `SHA256SUMS` 검증 스위트 (`Qwen4-35B-A3B`, `MiniCPM5-15B-A2.5B`, `Lumine2`, `cellgemma-e4b`, `Unlimited-SVG`, `PaddleOCR-VL-1.8`, `prelude-base`, `Nanbeige4.3-3B`, `flung-8b`, `Molmo3-8B` 등 **`27`종** 공개 · [컬렉션](https://huggingface.co/collections/IteraCompute/nvfp4-and-mxfp4-open-weight-quantizations-6b17b7402d966c3919ccd775)).
- **[`Qwen3.8-27B-NVFP4`](https://huggingface.co/IteraCompute/Qwen3.8-27B-NVFP4)** — 단일 RTX 5090용 vLLM 배포 가이드 및 검증 체크포인트.
- **[`qwen4-27b-nvfp4`](https://github.com/IteraCompute/qwen4-27b-nvfp4)** — `Qwen4-27B` 커뮤니티 NVFP4 준비 워크플로우 (출시된 `Qwen4-35B-A3B` 가중치는 `qwen4-35b-a3b-quant` 참조).

---

### 🧩 오픈소스 생태계 및 개발 도구

| 저장소 | 설명 | 주요 특징 |
| --- | --- | --- |
| 🛡️ **[agent-skills-mcp](https://github.com/IteraCompute/agent-skills-mcp/blob/main/README.ko.md)** | **보안 감사를 통과한 707+ AI Agent Skills & MCP 서버 디렉터리** (80+ 세부 분야, 매일 업데이트). | 정적 검사 + AI 라인별 감사 · `115`건 위협 차단 · SHA-256 CLI · 4개 언어 |
| 🔌 **[agent-connect](https://github.com/IteraCompute/agent-connect)** | 로컬에서 Claude Code, Codex 같은 코딩 도구를 원하는 모델 API에 연결하는 오픈소스 커넥터. | IteraCompute 기본 지원 · 모든 프로바이더 호환 |
| 🖥️ **[IteraBot-Releases](https://github.com/IteraCompute/IteraBot-Releases)** | **IteraBot** 공식 데스크톱 설치 파일 및 인앱 업데이트 배포 채널. | [Microsoft Store](https://apps.microsoft.com/detail/9MT45W3LQC6N) + 공식 데스크톱 배포 |
| 🚀 **[migration-kit](https://github.com/IteraCompute/migration-kit)** | Python, TypeScript 및 OpenCode 시작 예제 모음. | [요약](https://github.com/IteraCompute/migration-kit/tree/main/examples/summarizer) · [OpenCode](https://github.com/IteraCompute/migration-kit/tree/main/examples/opencode) · [검증 기록](https://github.com/IteraCompute/migration-kit/blob/main/docs/acceptance.md) |
| 💰 **[pricing](https://github.com/IteraCompute/pricing)** | 터미널에서 공개 모델 ID와 요금 메타데이터를 즉시 조회. | 경량 Python CLI |

---

### 🤝 업스트림 오픈소스 기여

[![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-PR_%2323439-090D16?style=flat-square&logo=vercel)](https://github.com/vercel/ai/pull/23439)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-PR_%2346837-087DFF?style=flat-square)](https://github.com/BerriAI/litellm/pull/46837)
[![Hugging Face JS](https://img.shields.io/badge/Hugging_Face_JS-PR_%232440-F59E0B?style=flat-square&logo=huggingface&logoColor=white)](https://github.com/huggingface/huggingface.js/pull/2440)
