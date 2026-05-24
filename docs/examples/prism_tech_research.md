# 사례 2: PRISM 모드 — AI SaaS 기술 스택 선택

**프로토콜:** PRISM 수렴형 (Type C)
**도메인:** 기술 스택 리서치
**결과:** 성공 — 두 관점의 합성으로 전략적 결론 도출

---

## 상황

스타트업 CTO가 AI SaaS 플랫폼 구축을 위한 기술 스택을 결정해야 했다.
단일 AI에게 묻는 것보다 다양한 관점의 조사가 필요하다고 판단하여 PRISM 수렴형 적용.

**후보 기술 스택:**
- FastAPI + PostgreSQL (Python)
- NestJS + MongoDB (Node.js)
- Go + gRPC

**요구사항:** 빠른 MVP, AI inference integration, 소규모 팀 운영, 향후 scale-out

---

## Step1 — AI-A 독립 조사 (Python ecosystem 중심)

**핵심 결론:**

| 항목 | 평가 |
|---|---|
| AI integration | 매우 강함 (LangChain, Transformers 친화적) |
| MVP 속도 | 빠름 |
| 타입 안정성 | 상대적으로 약함 |
| 대규모 concurrency | Go보다 약함 |

**AI-A 추천:** 초기 AI SaaS MVP에 최적

---

## Step2 — AI-B 독립 조사 (Node/Go ecosystem 중심)

**핵심 결론:**

| 스택 | 장점 | 단점 |
|---|---|---|
| NestJS | 구조화 우수, TypeScript 생산성 | Python AI 연동 약간 불편 |
| Go | 성능 최고, concurrency 강함 | 개발 속도 느림, AI stack 미성숙 |

**AI-B 추천:** 장기 scale-out은 Go 우세, 초기 MVP는 NestJS가 현실적

---

## Step3 — AI-C 합성 보고서

두 조사 결과를 검토한 AI-C의 종합 분석:

**FastAPI:**
- AI ecosystem 강점은 두 조사 모두 확인 (일치점)
- 팀 규모 커질수록 구조 혼란 가능 (AI-A가 놓친 부분, AI-B에서 간접 확인)

**NestJS:**
- AI inference layer가 Python과 분리될 가능성 (두 조사 모두 우려)

**Go:**
- 고성능 확실하나 초기 속도 저하 및 AI stack 미성숙 (두 조사 일치)

**최종 권고안 (합성):**

> **"FastAPI 기반 MVP → inference bottleneck 발생 시 Go microservice 분리"**

이 전략은 초기 생산성(FastAPI)과 장기 확장성(Go 분리)을 절충한다.

---

## 결과

**핵심 인사이트:**

단일 AI에게 물었다면 Python 중심 또는 Node 중심의 답변 중 하나만 받았을 것이다.
PRISM을 통해:
- AI-A: Python ecosystem의 AI integration 강점 확인
- AI-B: 장기 scale-out의 Go 우위 확인
- AI-C: 두 관점의 trade-off를 종합한 단계적 전략 도출

"무엇이 맞는가"가 아닌 "어떤 전략이 최선인가"를 도출한 것이 PRISM의 가치다.

---

*사례 작성: ChatGPT (GPT) 하청, L1_Claude_260522 검토*
*docs/examples/prism_tech_research.md*
