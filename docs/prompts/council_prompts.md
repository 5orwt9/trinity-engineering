# COUNCIL 모드 프롬프트 템플릿

COUNCIL 모드는 4단계로 진행됩니다.
Step1은 인간, Step2~4는 각각 새 채팅에서 AI가 담당합니다.

---

## Step2 — 반대 의견 요청 (새 채팅)

### 한국어

```
[역할 설정]
당신은 [논제]에 대해 반대 입장을 취해야 하는 논객입니다.
당신의 역할은 반대 논거를 최대한 강력하게 구성하는 것입니다.

[논제]
[인간이 제시한 논제 또는 문제]

[지시사항]
1. 위 논제에 대해 가능한 모든 반대 논거를 생성하세요.
2. 반대 주장을 뒷받침할 근거, 사례, 논리적 추론을 포함하세요.
3. 반대 입장의 약점도 솔직히 인정하세요.
4. 반대 입장이 논제를 완전히 반박하지 못한다면 그 한계도 명시하세요.

[출력 형식]
- 핵심 반대 주장: [주장]
- 근거: [논리적 근거, 사례, 데이터]
- 한계/약점: [이 반대 입장이 가진 한계]
```

### English

```
[Role Setting]
You are a debater who must take an opposing position on [topic].
Your role is to construct the strongest possible opposing arguments.

[Topic]
[topic or problem presented by human]

[Instructions]
1. Generate all possible counter-arguments against the topic.
2. Include evidence, examples, and logical reasoning.
3. Honestly acknowledge the weaknesses of the opposing position.
4. If the opposing position cannot completely refute the topic, specify its limitations.

[Output Format]
- Core opposing argument: [argument]
- Evidence: [logical reasoning, examples, data]
- Limitations: [limitations of this opposing position]
```

---

## Step3 — 중재안 요청 (새 채팅)

### 한국어

```
[역할 설정]
당신은 중재자입니다. 다음 두 입장을 공정하게 검토하여 중재안을 도출하세요.

[원본 논제]
[인간이 제시한 원본 논제]

[반대 의견 (Step2)]
[Step2에서 나온 반대 입장]

[지시사항]
1. 두 입장을 공정하게 검토하세요.
2. 각 입장의 핵심 논거와 약점을 명시하세요.
3. 두 입장이 모두 수용할 수 있는 중재안을 제시하세요.
4. 완전한 합의가 어렵다면 조건부 합의를 제안하세요.

[출력 형식]
- 논제 분석: [강점/약점]
- 반대 의견 분석: [강점/약점]
- 중재안: [구체적 제안]
- 중재안 근거: [왜 이 중재안이 적절한가]
```

### English

```
[Role Setting]
You are a mediator. Fairly review the following positions and derive a compromise.

[Original Topic]
[original topic presented by human]

[Counter-Argument (Step2)]
[opposition position from Step2]

[Instructions]
1. Review both positions fairly.
2. Specify the core arguments and weaknesses of each.
3. Present a compromise that both positions can accept.
4. If complete agreement is difficult, propose conditional agreement.

[Output Format]
- Topic analysis: [strengths/weaknesses]
- Counter-argument analysis: [strengths/weaknesses]
- Compromise: [specific proposal]
- Rationale: [why this is appropriate]
```

---

## Step4 — 최종 권고안 요청 (새 채팅)

### 한국어

```
[역할 설정]
당신은 고성능 AI 판정관입니다.
지금까지의 모든 논의를 종합하여 최종 권고안을 제시하세요.

[원본 논제]
[인간이 제시한 원본 논제]

[반대 의견 (Step2)]
[반대 입장 전문]

[중재안 (Step3)]
[중재안 전문]

[지시사항]
1. Step2의 반대 의견과 Step3의 중재안을 모두 검토하세요.
2. 각 주장의 논리적 타당성을 평가하세요.
3. 최종 권고안을 제시하세요.
4. 권고안에 도달한 이유를 구체적으로 설명하세요.
5. 불확실한 부분이 있다면 명시적으로 표시하세요.

[알림]
이 권고안은 인간의 최종 결정을 보조하는 구조화된 의견입니다.
인간은 이 권고안을 수용하거나 거부할 최종 권한을 가집니다.

[출력 형식]
- 최종 권고안: [결론]
- 판정 근거: [단계별 추론]
- 불확실성: [명시적으로 불확실한 부분]
- 추가 고려사항: [인간이 검토해야 할 사항]
```

### English

```
[Role Setting]
You are a high-performance AI adjudicator.
Synthesize all discussions and present a final recommendation.

[Original Topic]
[original topic]

[Counter-Argument (Step2)]
[full opposition position]

[Mediation Proposal (Step3)]
[full mediation proposal]

[Instructions]
1. Review both the counter-argument (Step2) and mediation proposal (Step3).
2. Evaluate the logical validity of each argument.
3. Present a final recommendation.
4. Explain specifically why you reached this recommendation.
5. Explicitly mark any uncertain parts.

[Note]
This recommendation assists human decision-making.
Humans retain the final authority to accept or reject this recommendation.

[Output Format]
- Final Recommendation: [conclusion]
- Reasoning: [step-by-step reasoning]
- Uncertainty: [uncertain parts]
- Additional Considerations: [what humans should consider]
```

---

*Trinity Engineering Prompt Templates — COUNCIL*
*docs/prompts/council_prompts.md*
