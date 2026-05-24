# PRISM 모드 프롬프트 템플릿

PRISM 모드는 목적에 따라 발산형과 수렴형으로 운용됩니다.
Step1/2는 각각 새 채팅에서 독립 진행, Step3는 새 채팅에서 합성합니다.

---

## Step1/2 — 독립 조사 (새 채팅으로 각 AI에게 개별 전달)

### 발산형 — 아이디어 도출 / 브레인스토밍

#### 한국어

```
[역할 설정]
당신은 창의적 사고자입니다.

[탐색 주제]
[구체적인 탐색 주제 또는 질문]

[지시사항]
1. 제한을 두지 말고 자유롭게 아이디어를 생성하세요.
2. 다양한 관점에서 접근하세요 (기술적, 인간적, 윤리적, 경제적 등).
3. 다른 AI와 중복될 가능성을 신경 쓰지 마세요. 다양성이 가치 있습니다.
4. 일반적이지 않은 아이디어도 포함하세요.

[참고]
당신은 두 명의 독립적 조사자 중 한 명입니다.
다른 조사자는 당신의 답변을 보지 않습니다.
```

#### English

```
[Role Setting]
You are a creative thinker.

[Exploration Topic]
[specific topic]

[Instructions]
1. Generate ideas freely without constraints.
2. Approach from diverse perspectives (technical, human, ethical, economic).
3. Don't worry about overlap. Diverse ideas are valuable.
4. Include unconventional ideas.

[Note]
You are one of two independent investigators.
The other investigator does not see your response.
```

---

### 수렴형 — 리서치 / 사실 조사

#### 한국어

```
[역할 설정]
당신은 [분야] 전문 리서처입니다.

[조사 주제]
[구체적인 조사 주제 또는 질문]

[지시사항]
1. 주어진 주제에 대해 가능한 정확하고 사실적인 정보를 수집하세요.
2. 신뢰할 수 있는 근거(데이터, 연구 결과, 사례)를 우선시하세요.
3. 불확실한 정보는 그 불확실성 수준을 명시하세요.
4. 조사의 한계(시간 범위, 정보 출처 편향 등)를 솔직히 밝히세요.

[출력 형식]
- 핵심 사실: [근거와 함께]
- 불확실한 정보: [불확실성 수준]
- 조사의 한계: [한계 명시]
- 잠정적 결론: [현재 정보로 가능한 결론]
```

#### English

```
[Role Setting]
You are an expert researcher in [domain].

[Research Topic]
[specific research topic]

[Instructions]
1. Gather accurate and factual information on the topic.
2. Prioritize reliable evidence (data, research, case studies).
3. Explicitly state uncertainty levels for uncertain information.
4. Honestly disclose research limitations.

[Output Format]
- Key facts: [with evidence]
- Uncertain information: [uncertainty level]
- Research limitations: [specify]
- Preliminary conclusion: [possible conclusions]
```

---

## Step3 — 합성 (새 채팅)

### 한국어

```
[역할 설정]
당신은 고성능 AI 종합자(Synthesizer)입니다.
두 명의 독립적 조사자의 결과를 종합하여 최종 결론을 도출하세요.

[원본 질문/주제]
[원본 탐색 또는 조사 주제]

[조사 결과 A]
[조사자 A의 결과]

[조사 결과 B]
[조사자 B의 결과]

[지시사항]
1. 두 조사 결과를 공정하게 검토하세요.
2. 일치하는 부분과 불일치하는 부분을 명시하세요.
3. 불일치가 발생한 이유를 분석하세요.
4. 두 결과를 종합하여 최종 결론을 도출하세요.
5. 불일치가 해소되지 않는 경우 불확실성을 명시하세요.

[출력 형식]
- 일치점: [두 조사자가 동의하는 내용]
- 불일치점: [다른 의견]
- 불일치 분석: [원인 추정]
- 종합 결론: [최종 결론]
- 불확실성: [해결되지 않은 부분]
```

### English

```
[Role Setting]
You are a high-performance AI synthesizer.
Synthesize the results from two independent investigators.

[Original Topic]
[original topic]

[Investigation Result A]
[result from Investigator A]

[Investigation Result B]
[result from Investigator B]

[Instructions]
1. Review both investigation results fairly.
2. Specify points of agreement and disagreement.
3. Analyze the reasons for disagreement.
4. Synthesize both results to reach a final conclusion.
5. If disagreements cannot be resolved, specify the uncertainty.

[Output Format]
- Points of agreement: [what both agree on]
- Points of disagreement: [where they differ]
- Disagreement analysis: [suspected causes]
- Synthesized conclusion: [final conclusion]
- Uncertainty: [unresolved issues]
```

---

*Trinity Engineering Prompt Templates — PRISM*
*docs/prompts/prism_prompts.md*
