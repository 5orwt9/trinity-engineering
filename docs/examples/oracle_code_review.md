# 사례 1: ORACLE 모드 — JWT 인증 코드 보안 검증

**프로토콜:** ORACLE (Type A)
**도메인:** 코드 보안 검증
**결과:** 성공 — 단일 AI 대비 추가 취약점 발견

---

## 상황

한 개발자가 사내 관리 시스템의 JWT 인증 미들웨어를 AI로 생성했다.
코드는 동작하지만 보안상 안전한지 확신이 없어 Trinity ORACLE 모드를 적용했다.

**구성:**
- AI-1: 범용 코드 생성 모델 (기능 중심)
- AI-2: 보안 특화 모델 (보안 중심)
- AI-3: 고성능 검증 모델 (R2 교차검증)

---

## R1 — 독립 생성

**프롬프트 (각 AI에게 새 채팅으로):**
```
Node.js Express JWT 인증 미들웨어를 작성하라.
관리자 권한 확인 포함.
보안상 취약점 여부도 함께 검토하라.
타 AI의 답변을 보지 않은 상태에서 독립적으로 판단하라.
```

### AI-1 답변 (기능 중심)

```javascript
const jwt = require('jsonwebtoken');

function auth(req, res, next) {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ error: 'No token' });
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    if (decoded.role !== 'admin') return res.status(403).json({ error: 'Forbidden' });
    req.user = decoded;
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid token' });
  }
}
```

**AI-1 자체 평가:** 단순하고 동작 가능. Bearer prefix 처리 누락 인식.

### AI-2 답변 (보안 중심)

```javascript
const jwt = require('jsonwebtoken');

function auth(requiredRole = 'admin') {
  return (req, res, next) => {
    const authHeader = req.headers.authorization;
    if (!authHeader?.startsWith('Bearer ')) {
      return res.status(401).json({ error: 'Malformed authorization header' });
    }
    const token = authHeader.split(' ')[1];
    try {
      const decoded = jwt.verify(token, process.env.JWT_SECRET, {
        algorithms: ['HS256']
      });
      if (!decoded.role) return res.status(403).json({ error: 'Role missing' });
      if (decoded.role !== requiredRole) return res.status(403).json({ error: 'Insufficient privilege' });
      req.user = { id: decoded.sub, role: decoded.role };
      next();
    } catch (err) {
      if (err.name === 'TokenExpiredError') return res.status(401).json({ error: 'Token expired' });
      return res.status(401).json({ error: 'Invalid token' });
    }
  };
}
```

**AI-2 자체 평가:** algorithm 제한, header 검증 추가. issuer/audience 미검증 인식.

---

## R2 — 독립 검증

각 AI의 기존 채팅에서 타 AI 답변을 첨부하고 Adversarial Reviewer 프롬프트 적용.

### AI-3 교차검증 결과

**AI-1 문제점 지적:**
- `authorization` 헤더 전체가 `jwt.verify`에 입력될 수 있음 (Bearer prefix 미제거)
- algorithm allowlist 없음 → algorithm confusion 공격 가능성
- issuer/audience 미검증 → 외부 발급 토큰 신뢰 위험

**AI-2 문제점 지적:**
- `jwt.verify`에 `issuer`, `audience` 옵션 누락
- revocation 처리 없음 → 탈취 토큰 지속 유효
- `authHeader.split(' ')[1]` → multiple-space edge case 취약 가능성

**최종 권고안:**
```javascript
jwt.verify(token, process.env.JWT_SECRET, {
  algorithms: ['HS256'],
  issuer: 'auth.mycompany.com',
  audience: 'admin-api'
});
```

추가 권고: Redis 기반 revocation, refresh token rotation, audit logging

---

## 결과

| 항목 | 결과 |
|---|---|
| 기본 구조 | AI-2 채택 |
| 보안 강화 | AI-3 권고 반영 |
| AI-1 코드 | 폐기 |
| 인간 개발자 | 최종 승인 |

**핵심 인사이트:**

단일 AI 사용 시 AI-1 또는 AI-2의 답변 중 하나만 받았을 것이다. Trinity ORACLE 모드를 통해:
- AI-1이 발견하지 못한 보안 강화 사항 → AI-2가 발견
- AI-2가 놓친 issuer/audience 검증 → AI-3 교차검증에서 발견
- 두 AI가 모두 놓친 revocation → AI-3이 추가 권고

단일 AI 대비 더 많은 취약점이 구조적으로 노출되었다.

---

*사례 작성: ChatGPT (GPT) 하청, L1_Claude_260522 검토*
*docs/examples/oracle_code_review.md*
