# CRI 수식 상세 명세 (실험적)

> ⚠️ **이 문서는 실험적 초안입니다.**
> 가중치와 임계값은 실증 검증 전입니다.
> 커뮤니티의 검증 기여를 환영합니다.

---

## CRI 개요

CRI(Consensus Reliability Index, 합의 신뢰도 지수)는
Trinity Engineering의 합의 품질을 추적하기 위한 개념 지표입니다.
구현체(NEXUS Engine)가 자동으로 계산하며, 사용자는 수동 계산이 불필요합니다.

---

## 전처리 규칙 (수식보다 먼저 적용)

```
Rule 1: Sycophancy 경고
  조건: Round 1에서 모든 AI가 즉시 동일 결론 수용
  처리: CRI 계산 중단 → "허위 합의 의심" 경고 + 재검토 요청
  근거: CONSENSAGENT (ACL 2025) — Round 1 즉각 동의는
        Sycophancy의 주요 신호

Rule 2: Deadlock
  조건: 라운드 제한 초과 후에도 합의 실패
  처리: CRI = 0, Reject + 인간 에스컬레이션

Rule 3: 정상 수렴
  조건: Rule 1, 2에 해당하지 않는 경우
  처리: 아래 수식 적용
```

---

## CRI 수식 초안

```
CRI = κ × α + S × β - R × γ

κ (Kappa):    Cohen's Kappa 기반 AI 간 합의도
              우연에 의한 합의를 제거한 실질 동의율
              계산: κ = (Po - Pe) / (1 - Pe)
              Po = 관찰 합의율, Pe = 기대 합의율
              
S (Semantic): 코사인 유사도 기반 의미적 수렴도
              임베딩 모델로 답변 쌍별 유사도 계산 후 평균
              
R (Round):    소요 라운드 / 최대 라운드 (감점 요소)

초안 가중치: α=0.45, β=0.40, γ=0.15
```

**가중치 선택 근거:**
Jain et al. (2026) "Multi-LLM Thematic Analysis"에서
Cohen's Kappa(κ=0.842~0.907)와 코사인 유사도의 조합이
인간 판단과 높은 상관관계를 실증.
κ를 주요 지표로, 코사인 유사도를 보조 지표로 설정.

---

## 상태 분기 (초안)

```
CRI ≥ 0.75 → Accept (고신뢰, 채택 권고)
0.45 ≤ CRI < 0.75 → Review (인간 검토 권고)
CRI < 0.45 → Reject / Escalate (신뢰 불충분)
```

**주의:** 이 임계값은 도메인에 따라 조정이 필요합니다.
고위험 도메인(의료, 법률, 금융)에서는 Accept 임계값을 높이세요.

---

## 이전 C_norm 수식 (폐기 — 수학적 오류)

v0.7.0까지 사용하던 수식:
```
C_norm = min(max(C, 0.3), 0.7) / 0.7
```

**폐기 이유:**
- C = 0.9일 때 C_norm = 1.0 (최고점) → 고수렴 패널티가 없음
- "수렴이 너무 높으면 감점" 의도와 정반대로 작동
- v0.8.0에서 κ+S 기반으로 재설계

---

## 구현 참고

구현체에서 CRI를 자동 계산하려면:

```python
# 개념적 의사 코드 (실제 구현은 구현체에 따라 다름)

def calculate_cri(session):
    # 전처리 규칙 확인
    if is_sycophancy(session):
        return CRIResult(status="SYCOPHANCY_WARNING")
    if is_deadlock(session):
        return CRIResult(score=0, status="DEADLOCK")
    
    # 구성 요소 계산
    kappa = compute_cohens_kappa(session.final_answers)
    semantic = compute_cosine_similarity(session.final_answers)
    round_cost = session.rounds / session.max_rounds
    
    # CRI 계산
    cri = kappa * 0.45 + semantic * 0.40 - round_cost * 0.15
    
    # 상태 분기
    if cri >= 0.75:
        status = "ACCEPT"
    elif cri >= 0.45:
        status = "REVIEW"
    else:
        status = "REJECT"
    
    return CRIResult(score=cri, status=status)
```

---

## 미해결 문제 (커뮤니티 기여 환영)

1. **κ 측정 방법:** LLM-as-a-Judge 접근 vs 임베딩 클러스터링 — 어느 방식이 더 적합한가?
2. **도메인별 가중치:** 코드 검증 vs 정책 수립 vs 리서치에서 최적 가중치는?
3. **3개 이상 AI:** Fleiss' Kappa를 사용해야 하는가?
4. **임계값 검증:** 실제 데이터에서 0.75, 0.45가 적절한가?

---

*docs/cri_spec.md — Trinity Engineering v0.8.0*
*실험적 문서 — 커뮤니티 기여 환영*
