# ADR-001: BFF 인증 패턴 (Gateway 세션 쿠키 기반)

> **상태:** 승인(Accepted)
> **작성일:** 2025-09-01
> **작성자:** QuREKA Console 팀

## 맥락 (Context)

QuREKA Console은 양자 컴퓨팅 플랫폼의 프론트엔드로, Keycloak OIDC를 통해 사용자를 인증합니다. 브라우저에서 API 서버로의 인증 정보 전달 방식을 결정해야 했습니다.

SPA에서 일반적으로 사용하는 토큰 기반 인증(Access Token을 localStorage에 저장)은 XSS 공격에 취약하고, 토큰 갱신 로직이 클라이언트에 복잡성을 추가합니다.

## 결정 (Decision)

**BFF(Backend-for-Frontend) 패턴을 채택**합니다. API Gateway가 세션 관리를 담당하고, 브라우저는 httpOnly SESSION 쿠키만을 사용합니다.

구현 계층:
- `fetchGateway`: 최하위 — BFF 모드에서 `credentials: 'include'`로 세션 쿠키 자동 포함, Dev 모드에서 Next.js 프록시 경유
- `fetchGatewayWithSilentRefresh`: 401 발생 시 `/api/session/refresh` POST로 세션 갱신 후 1회 재시도
- `fetchWithAuth`: 최상위 — 갱신 실패 시 `/login`으로 리다이렉트

Dev 모드에서는 `DEV_SESSION_ID`를 `.env.local`에 설정하고, Next.js API Route(`/api/dev-proxy`)가 서버사이드에서 쿠키를 주입합니다.

## 고려한 대안 (Alternatives Considered)

| 대안 | 장점 | 단점 | 탈락 사유 |
|------|------|------|-----------|
| Access Token in localStorage | 구현 단순 | XSS 취약, 토큰 갱신 복잡 | 보안 기준 미달 |
| Access Token in httpOnly Cookie (직접 관리) | 보안 향상 | 쿠키 관리 서버 직접 구현 필요 | Gateway에서 이미 제공 |
| NextAuth.js 직접 세션 | Next.js 생태계 통합 | Keycloak Gateway와 이중 세션 | 아키텍처 복잡성 증가 |

## 결과 (Consequences)

### 긍정적 결과

- Access Token이 클라이언트(브라우저)에 절대 노출되지 않음
- 세션 갱신 로직이 단일 함수(`refreshSessionSilently`)에 격리
- 동시 요청 시 세션 갱신이 한 번만 실행됨 (`refreshInFlight` 패턴)

### 부정적 결과 / 트레이드오프

- Dev 모드에서 별도 프록시 API Route 필요 (`/api/dev-proxy`)
- `DEV_SESSION_ID` 만료 시 개발자가 수동으로 갱신해야 함
- CORS 설정이 Gateway 레벨에서 정확히 맞아야 `credentials: 'include'`가 동작

## 관련 문서

- `src/lib/fetchWithAuth.ts` — 구현 코드
- `src/app/api/dev-proxy/` — Dev 모드 프록시
