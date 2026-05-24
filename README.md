# Trinity Engineering

> **단일 AI의 환각은 구조적으로 제거 불가능하다.**
> Trinity Engineering은 복수 독립 AI의 교차검증으로 이를 구조적으로 감소시키는 방법론이다.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status: Draft](https://img.shields.io/badge/Status-Draft%20v0.8-orange.svg)](trinity_engineering.md)
[![Language: Korean](https://img.shields.io/badge/Language-Korean%20(English%20planned)-blue.svg)]()

---

> ⚠️ **이 문서는 v0.8 Draft입니다.**
> CRI(합의 신뢰도 지수)는 개념 초안이며 실증 검증 전입니다.
> 비평과 기여를 환영합니다 — [Issues](../../issues)와 [Discussions](../../discussions)에 자유롭게 의견을 남겨주세요.

---

## 30초 요약

| | |
|---|---|
| **무엇인가** | AI 출력 신뢰 확보를 위한 합의 설계 방법론 |
| **왜 필요한가** | 단일 AI의 환각·편향은 구조적으로 제거 불가능 |
| **어떻게 작동하는가** | 서로 다른 제공자의 복수 AI가 독립 생성 → 교차검증 → 합의 |
| **핵심 원칙** | 제공자 독립성 / 반박 기반 검증 / 강제 합의 금지 / 인간 최종 책임 |
| **프로토콜** | ORACLE / COUNCIL / PRISM / RELAY / AGORA |

---

## 빠른 시작 (5분)

**지금 바로 ORACLE 모드를 시도해보세요:**

1. 서로 다른 제공자의 AI 3개를 준비합니다 (예: Claude, Gemini, ChatGPT)
2. 각각에게 새 채팅을 열고 동일한 질문을 제시합니다 — 서로의 답변을 보지 않은 상태에서
3. 3개의 답변이 나오면, 각 AI의 기존 채팅에서 타 AI의 답변을 첨부하고 재평가를 요청합니다
4. 2개 이상이 같은 결론에 수렴하면 채택합니다

**프롬프트 템플릿:** [docs/prompts/](docs/prompts/)

---

## 프로토콜 선택 가이드

```
내 문제에 정답이 하나 있는가?     → ORACLE  (팩트 검증, 코드 검토)
복잡한 의사결정이 필요한가?       → COUNCIL (정책, 아키텍처 설계)
정보를 수집·합성해야 하는가?     → PRISM   (리서치, 시장조사)
찬반 논쟁이 필요한가?             → RELAY   (윤리적 판단, 비교)
다양한 관점이 필요한가?           → AGORA   (창의적 기획, 복잡한 문제)
```

---

## 문서 구조

```
trinity-engineering/
├── README.md                    ← 지금 읽고 있는 파일
├── trinity_engineering.md       ← 방법론 본문 (v0.8)
├── CHANGELOG.md                 ← 버전별 변경 이력
├── CONTRIBUTING.md              ← 기여 가이드
├── LICENSE                      ← MIT License
│
├── docs/
│   ├── prompts/
│   │   ├── oracle_prompts.md    ← ORACLE 프롬프트 템플릿 (한/영)
│   │   ├── council_prompts.md   ← COUNCIL 프롬프트 템플릿 (한/영)
│   │   └── prism_prompts.md     ← PRISM 프롬프트 템플릿 (한/영)
│   ├── examples/
│   │   ├── EXAMPLES.md          ← 사례 모음 인덱스
│   │   ├── oracle_code_review.md   ← ORACLE: JWT 코드 검증 사례
│   │   ├── prism_tech_research.md  ← PRISM: 기술 스택 리서치 사례
│   │   └── common_mode_failure.md  ← 실패 사례: Common-mode Failure
│   └── cri_spec.md              ← CRI 수식 상세 (실험적)
│
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── critique.md          ← 비평 이슈 템플릿
    │   └── bug_report.md        ← 오류 신고 템플릿
    └── DISCUSSION_TEMPLATE/
        └── general.md           ← 일반 토론 템플릿
```

---

## Trinity Engineering이 아닌 것 (What Trinity is NOT)

오해를 방지하기 위해 명시합니다:

- ❌ 단순 ensemble prompting (멀티 프롬프트)이 아닙니다
- ❌ 자동 합의 엔진이 아닙니다 — 인간의 최종 판단을 보조합니다
- ❌ 정확성 보장 시스템이 아닙니다 — 오류를 구조적으로 **감소**시킵니다
- ❌ NEXUS Engine 전용 방법론이 아닙니다 — 어떤 도구로도 구현 가능합니다
- ❌ 모든 문제에 적용해야 하는 것이 아닙니다 — 고위험·복잡 문제에 집중하세요

---

## 실증 근거

이 방법론의 이론적 기반을 뒷받침하는 연구:

| 연구 | 핵심 결과 |
|---|---|
| Council Mode (Wu et al., 2026, [arXiv:2604.02923](https://arxiv.org/abs/2604.02923)) | 이종 멀티에이전트 합의로 환각 35.9% 감소 |
| Epistemic Field Theory (Research Square, 2026) | 멀티모델 합의 AUC=0.787, 오류 독립 가정 반증 |
| Multi-Agent Debate (Du et al., 2023) | 복수 AI 반박·수렴의 정확도 향상 실증 |

---

## 기여하기

이 방법론은 **Living Document**입니다. 여러분의 기여로 발전합니다.

- **비평**: [Issues](../../issues)에 `critique` 레이블로 등록
- **사례 공유**: [Discussions](../../discussions)에 실제 사용 경험 공유
- **문서 수정**: Pull Request 환영
- **구현체**: 타 구현체 개발자는 [CONTRIBUTING.md](CONTRIBUTING.md) 참조

자세한 기여 방법: [CONTRIBUTING.md](CONTRIBUTING.md)

---

## 참조 구현체

**NEXUS Engine** — Trinity Engineering의 참조 구현 프레임워크
- 상태: 개발 중 (ORACLE / COUNCIL / PRISM 구현 완료)
- GitHub: [링크 예정]

*더 나은 구현체의 등장을 환영합니다.*

---

*trinity-engineering v0.8.0 — © 2026 MIT License*
*서로 다른 복수 제공자의 AI와 인간의 협업으로 작성되었다*
