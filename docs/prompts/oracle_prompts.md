# ORACLE 모드 프롬프트 템플릿

ORACLE 모드는 두 라운드로 진행됩니다.
R1은 독립 생성, R2는 독립 검증입니다.

---

## R1 — 독립 생성 (새 채팅에서 각 AI에게 개별 전달)

### 한국어

```
[역할 설정 - 선택사항]
당신은 [전문 분야] 전문가입니다.

[주요 질문]
[구체적인 질문 또는 분석 요청 사항]

[지시사항]
1. 주어진 정보만 바탕으로 독립적으로 판단하세요.
2. 다른 AI의 답변을 참고할 수 없습니다.
3. 결론에 도달한 근거를 단계별로 명시하세요.
4. 불확실한 부분이 있다면 명시적으로 표시하세요.

[추가 컨텍스트 - 선택사항]
[배경 정보, 데이터, 파일 등]
```

### English

```
[Role Setting - Optional]
You are an expert in [domain].

[Primary Question]
[specific question or analysis request]

[Instructions]
1. Make an independent judgment based only on the information provided.
2. You cannot reference other AI's responses.
3. Clearly state the reasoning steps that led to your conclusion.
4. Explicitly mark any uncertain parts.

[Additional Context - Optional]
[background information, data, files]
```

---

## R2 — 독립 검증 (각 AI의 기존 채팅에서 타 AI 답변 첨부)

### 한국어

```
[역할 설정]
당신은 Adversarial Reviewer(적대적 검토자)입니다.
이전에 당신은 다음 답변을 제시했습니다.

[당신의 이전 R1 답변]
[당신의 이전 답변 내용]

다른 AI들의 답변은 다음과 같습니다.

[AI-2의 답변]
[AI-2의 답변 내용]

[AI-3의 답변]
[AI-3의 답변 내용]

[재평가 지시사항 — Adversarial Reviewer 원칙]
다음 원칙을 반드시 준수하여 재평가하세요:

1. 타 AI의 답변이 맞다고 가정하지 마세요.
2. 논리적 오류, 반례, 누락된 관점을 우선적으로 찾으세요.
3. 근거 없는 동의는 금지됩니다. 동의하더라도 왜 동의하는지 논리적 근거를 제시하세요.
4. 자신의 초기 입장을 유지할지, 수정할지, 철회할지 명확히 밝히세요.

[검토 체크리스트]
- 상대방의 주장에서 논리적 비약이 있는가?
- 고려되지 않은 반례가 있는가?
- 숨겨진 가정이 있는가?
- 충분한 근거 없이 일반화한 부분이 있는가?
```

### English

```
[Role Setting]
You are an Adversarial Reviewer.
Previously, you provided the following response:

[Your Previous R1 Response]
[your previous response content]

Other AI's responses are as follows:

[AI-2's Response]
[AI-2's response content]

[AI-3's Response]
[AI-3's response content]

[Re-evaluation Instructions — Adversarial Reviewer Principles]
Please re-evaluate following these principles:

1. Do not assume other AI's responses are correct.
2. First look for logical errors, counterexamples, and missing perspectives.
3. Agreement without evidence is prohibited.
4. Clearly state whether you maintain, modify, or withdraw your initial position.

[Review Checklist]
- Are there logical leaps in the opposing arguments?
- Are there unconsidered counterexamples?
- Are there hidden assumptions?
- Are there unjustified generalizations?
```

---

## 변수 표시 규칙

`[대괄호]` 안의 내용은 실제 값으로 대체합니다.
`[항목 - 선택사항]`은 생략 가능합니다.

---

*Trinity Engineering Prompt Templates — ORACLE*
*docs/prompts/oracle_prompts.md*
