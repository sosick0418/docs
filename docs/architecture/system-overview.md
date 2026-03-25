# 시스템 개요 (System Overview)

> 이 문서는 QuREKA Console의 전체 아키텍처를 기술합니다.
> 하네스 엔지니어링의 **정보제공(Inform)** 기둥에 해당하며, AI 에이전트와 신규 팀원 모두가 시스템의 전체 그림을 이해할 수 있도록 합니다.

## 1. 시스템 위치

QuREKA Console은 QubeStack 양자 컴퓨팅 플랫폼의 프론트엔드 콘솔입니다.

```
┌──────────────────────────────────────────────────────────┐
│                     QubeStack Platform                    │
│                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │   Portal     │  │   Console    │  │   Community    │  │
│  │  (Landing)   │  │ (이 프로젝트) │  │    (Forum)     │  │
│  └─────────────┘  └──────┬───────┘  └────────────────┘  │
│                          │                                │
│                   ┌──────▼───────┐                        │
│                   │ API Gateway  │  ← Keycloak OIDC       │
│                   │  (SESSION)   │                        │
│                   └──────┬───────┘                        │
│                          │                                │
│          ┌───────────────┼───────────────┐                │
│          │               │               │                │
│  ┌───────▼──┐   ┌───────▼──┐   ┌───────▼──┐             │
│  │ IAM      │   │ Billing  │   │ Quantum  │             │
│  │ Engine   │   │ Service  │   │ Job Mgr  │             │
│  └──────────┘   └──────────┘   └──────────┘             │
│                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐             │
│  │JupyterHub│   │ Support  │   │  Docs    │             │
│  │ (PadHub) │   │ (Zammad) │   │ (GitBook)│             │
│  └──────────┘   └──────────┘   └──────────┘             │
└──────────────────────────────────────────────────────────┘
```

## 2. 프론트엔드 아키텍처

### 프레임워크 스택

```
Next.js 14 (App Router)
  └── Refine v4 (데이터 레이어 + 라우팅)
        ├── SimpleRest Data Provider (fetchWithAuth 래핑)
        └── Mantine v6 UI Integration
              ├── @emotion/react (스타일링 엔진)
              └── Tailwind CSS 3 (유틸리티 보조)
```

### 인증 흐름

```
[브라우저]
    │ SESSION 쿠키 자동 포함
    ▼
[fetchWithAuth]
    │ 401 발생?
    ├── No → 정상 응답 반환
    └── Yes → [fetchGatewayWithSilentRefresh]
                  │ POST /api/session/refresh
                  ├── 성공 → 원래 요청 재시도
                  └── 실패 → /login 리다이렉트
                              (Dev 모드: 콘솔 에러 출력)
```

### 상태 관리 구조

```
[Zustand Stores]
    ├── dashboardStore   ← persist (localStorage) → 위젯 레이아웃, 설정
    ├── userStore        ← API 동기화 → 사용자 프로필, 권한
    ├── notificationStore                → 알림 큐, 히스토리
    ├── invitationStore                  → 조직 초대 관리
    ├── chatbotStore                     → 챗봇 UI 상태
    └── logoutStore                      → 로그아웃 처리
```

## 3. 페이지 구조

| 경로 | 기능 | 핵심 컴포넌트 |
|------|------|---------------|
| `/` | 커스터마이즈 대시보드 | `DashboardLayout`, `WidgetWrapper`, widgets/* |
| `/organization/` | 조직 관리 | 멤버 초대, 역할 관리 |
| `/environment/` | JupyterLab 개발환경 | 환경 목록, 생성/시작/중지 |
| `/jobs/` | 양자 작업 관리 | 작업 목록, 상태 추적, 트렌드 |
| `/resources/` | 양자 리소스 | 가용 리소스 조회 |
| `/billing/` | 결제/구독 | 구독 관리, 크레딧, 결제 이력 |
| `/plan/` | 플랜 비교 | 플랜 비교/업그레이드 |
| `/profile/` | 사용자 프로필 | 개인정보 수정 |
| `/login/`, `/signup/`, `/join/` | 인증 | 로그인, 회원가입, 초대 수락 |

## 4. 배포 환경

| 환경 | 도메인 | 용도 |
|------|--------|------|
| Local | `localhost:3000` | 개발자 로컬 (Dev 프록시 사용) |
| Development | `console.qurea-dev.sdt.services` | 내부 개발 테스트 |
| Testbed | `console.testbed.qureka.io` | 통합 테스트 |
| Demo | `console.demo.qureka.io` | 고객 데모 |
| Demo-Staging | `console.demo-staging.qureka.io` | 데모 사전 검증 |
| Production | `console.qureka.io` | 실서비스 |

각 환경은 `.env.{환경명}` 파일로 설정되며, Dockerfile이 환경별로 분리되어 있습니다.

## 5. 외부 연동 서비스

| 서비스 | 용도 | 연동 방식 |
|--------|------|-----------|
| Keycloak | OIDC 인증 | Gateway 경유 (BFF) |
| PortOne | 결제 (카드, 계좌이체) | Browser SDK |
| JupyterHub (PadHub) | 개발환경 관리 | Gateway API 경유 |
| Flowise | 챗봇 | Embed SDK |
| Google Analytics | 사용자 분석 | gtag.js |
| NTFY | 실시간 알림 | WebSocket/SSE |
