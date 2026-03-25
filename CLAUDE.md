# CLAUDE.md

> **하네스 엔지니어링 원칙 적용** — 이 문서는 AI 코딩 에이전트가 코드를 생성·수정할 때 따라야 하는 **제약(Constrain) → 정보제공(Inform) → 검증(Verify) → 교정(Correct)** 루프를 정의합니다.

## Project Overview

QuREKA Console — QubeStack 양자 컴퓨팅 플랫폼의 대시보드/콘솔 웹 애플리케이션.
Refine 기반 Next.js 14 (App Router), Mantine v6 UI, BFF 인증 아키텍처.

## Commands

```bash
pnpm install    # 의존성 설치
pnpm dev        # 개발 서버 (NODE_OPTIONS=--max_old_space_size=4096)
pnpm build      # 프로덕션 빌드
pnpm lint       # ESLint
pnpm analyze    # 번들 분석
```

---

## 1. Constrain — 불변 규칙 (위반 시 즉시 반려)

AI 에이전트 및 개발자가 코드를 생성·변경할 때, 아래 규칙은 **예외 없이** 준수해야 합니다. 이 규칙들은 하네스 아키텍처의 첫 번째 기둥인 "결정론적 가드레일"에 해당합니다.

### 기술 스택 버전 잠금

- **Mantine v6 API만 사용** — v7 API(예: `@mantine/core/styles`, CSS Modules 패턴)는 절대 사용하지 않습니다. `@emotion/react` 기반 스타일링을 유지합니다.
- **React 18** — React 19 전용 API(예: `use()` hook, Server Actions)를 사용하지 않습니다.
- **Next.js 14 App Router** — Pages Router 패턴(`getServerSideProps` 등)을 혼용하지 않습니다.
- **Zustand v5** — v4 이하의 deprecated 패턴(`create()(...)`)을 사용하지 않습니다.

### 데이터 통신 규칙

- **모든 API 호출은 `fetchWithAuth` 또는 Refine data provider 경유** — 직접 `fetch()`나 `axios`를 사용하지 않습니다. BFF 세션 쿠키 자동 포함과 401 silent refresh 흐름이 보장되어야 합니다.
- **API URL은 반드시 `NEXT_PUBLIC_BASE_API_URL` 환경변수를 통해 구성** — 하드코딩된 URL 금지.
- **Pagination은 Spring 스타일** — `page`(0-based), `size`, `sort` 파라미터를 사용합니다.

### 보안 가드레일

- **PII/시크릿 노출 금지** — `console.log`에 토큰, 세션 ID, 개인정보를 출력하지 않습니다. `.env*` 파일의 시크릿 값(`DEV_SESSION_ID`, `PORTONE_CHANNEL_KEY` 등)을 코드에 하드코딩하지 않습니다.
- **`"use client"` 디렉티브 준수** — 클라이언트 전용 코드(hooks, browser API, Zustand store)에는 반드시 `"use client"`를 선언합니다.

### i18n 필수 규칙

- **UI에 표시되는 모든 텍스트는 `next-intl` 키 사용** — 하드코딩된 한국어/영어 문자열 금지.
- **번역 키를 추가하면 `ko/common.json`과 `en/common.json` 양쪽에 반드시 추가** — 한쪽만 추가하면 런타임 fallback 경고 발생.

### 컴포넌트 구조 규칙

- **컴포넌트 폴더는 PascalCase** — `src/components/MyComponent/index.tsx` 패턴.
- **SVG 아이콘은 `@svgr/webpack`으로 import** — `src/assets/icons/` 에 배치 후 컴포넌트로 import합니다.
- **Zustand store 변경 시 `persist` 미들웨어 유지** — `dashboardStore` 등 localStorage 연동 store에서 persist 설정을 제거하지 않습니다.

### ESLint 자동 강제 규칙

위 규칙 중 다수는 `.eslintrc.json`에서 자동으로 검증됩니다. `pnpm lint`로 확인합니다.

- **`no-restricted-imports`** (error) — `axios` import 차단, `@mantine/core/styles` (v7) import 차단
- **`no-console`** (warn) — `console.log` 사용 시 경고. `console.error`, `console.warn`만 허용
- **`no-restricted-syntax`** (warn) — 하드코딩 URL (`https://...`) 감지
- **`@typescript-eslint/no-explicit-any`** (warn) — `any` 타입 사용 시 경고, `unknown` 또는 구체 타입 권장
- **`@typescript-eslint/naming-convention`** (warn) — 변수는 camelCase/PascalCase/UPPER_CASE, 타입은 PascalCase, 파라미터는 camelCase
- **`complexity`** (warn) — 함수당 순환 복잡도 15 이하
- **`prefer-const`** (error) — 재할당 없는 변수는 반드시 `const`

---

## 2. Inform — 핵심 아키텍처 컨텍스트

코드를 이해하고 올바른 변경을 하기 위해 필요한 참조 정보입니다.

### Tech Stack

- **Framework:** Next.js 14 (App Router) + Refine v4
- **UI:** Mantine v6 (`@emotion/react`) + Tailwind CSS 3
- **State:** Zustand v5 (`src/stores/`)
- **Auth:** BFF 패턴 — Gateway SESSION 쿠키 기반, Dev 모드에서는 Next.js 프록시 경유
- **i18n:** next-intl v4 (ko/en), `src/locales/`
- **Data Fetching:** Refine SimpleRest data provider + `fetchWithAuth` (BFF)
- **Payment:** PortOne Browser SDK
- **Package Manager:** pnpm

### Architecture

```
src/
├── app/               # App Router 페이지 (layout.tsx, page.tsx 패턴)
├── components/        # UI 컴포넌트 (PascalCase 폴더)
│   ├── common/        # 공용: DataTable, PageHeader, Filter 등
│   └── dashboard/     # 대시보드: DashboardLayout, WidgetWrapper, widgets/
├── hooks/             # 커스텀 훅 (useBilling, useDashboardConfig 등)
├── providers/         # Refine data-provider, notification-provider
├── stores/            # Zustand stores (dashboard, user, notification, invitation, chatbot, logout)
├── lib/               # fetchWithAuth, theme, creditFormat, gtag
├── config/            # config.ts (사이드바), constants.ts (beta 허용 이메일)
├── locales/           # i18n JSON (en/ko)
├── types/             # TypeScript 타입 정의 (18개 파일)
├── utils/             # 유틸: notificationUtils, dateFormat
└── assets/icons/      # SVG 아이콘 (@svgr/webpack)
```

### Path Aliases

- `@/*` → `src/*`
- `@components/*` → `src/components/*`

### 데이터 흐름

```
[Browser] → fetchWithAuth (BFF 세션 쿠키 자동 포함)
         → 401 시 silent refresh 시도
         → 실패 시 /login 리다이렉트
         → Refine data provider가 래핑하여 CRUD 제공
```

### 환경변수 구조

| 환경 | 파일 | 도메인 패턴 |
|------|------|-------------|
| Local (Dev) | `.env.local` | `qurea-dev.sdt.services` |
| Development | `.env.development` | `qurea-dev.sdt.services` |
| Testbed | `.env.testbed` | `testbed.qureka.io` |
| Demo | `.env.demo` | `demo.qureka.io` |
| Demo-Staging | `.env.demo-staging` | `demo-staging.qureka.io` |
| Production | `.env.production` | `qureka.io` |

### 주요 타입 참조

위젯 타입은 `src/types/dashboard.ts`에 정의되어 있으며, 현재 지원 위젯: `jobs`, `jobTrend`, `credits`, `apiKey`, `resources`, `organizations`, `planSummary`, `envRun`, `envList`, `custom`.

---

## 3. Verify — 변경 후 검증 체크리스트

코드 변경을 완료한 후, 아래 항목을 순서대로 확인합니다.

### 빌드 검증 (자동화 가능)

- [ ] `pnpm build` 성공 — TypeScript 컴파일 에러 0건
- [ ] `pnpm lint` 통과 — ESLint 경고/에러 0건
- [ ] 새로 추가한 i18n 키가 `ko/common.json`과 `en/common.json` 양쪽에 존재

### 기능 검증 (수동 확인)

- [ ] 새 컴포넌트가 반응형으로 동작하는지 확인 (`useElementBreakpoint` 또는 Mantine `useMediaQuery` 활용)
- [ ] Zustand persist store 변경 시, 기존 localStorage 데이터와의 마이그레이션 호환성 확인
- [ ] SSR/하이드레이션 불일치 경고가 콘솔에 없는지 확인
- [ ] `fetchWithAuth` 경유 API 호출에서 401 → silent refresh → 재시도 흐름이 정상 동작하는지 확인

### 보안 검증

- [ ] 새로 추가된 `console.log`에 민감 정보(토큰, 세션, 이메일 등)가 포함되지 않았는지 확인
- [ ] `.env*` 파일에 새 시크릿 추가 시, `.gitignore`에 해당 파일이 포함되어 있는지 확인

---

## 4. Correct — 알려진 함정과 교정 패턴

반복되는 실수를 방지하기 위한 교정 레퍼런스입니다. 상세 내용은 [`docs/evaluation/known-pitfalls.md`](docs/evaluation/known-pitfalls.md)를 참조합니다.

### react-grid-layout ESM/CJS 이슈

```typescript
// ❌ 잘못된 패턴 — SSR에서 "WidthProvider is not a function" 에러
import { WidthProvider, Responsive } from "react-grid-layout";

// ✅ 올바른 패턴 — 동적 import + default 폴백
const lib = mod.default ?? mod;
const ResponsiveGridLayout = lib.WidthProvider(lib.Responsive);
```

### Zustand 하이드레이션 불일치

```typescript
// ❌ 잘못된 패턴 — SSR과 클라이언트 초기값 불일치로 경고 발생
const widgets = useDashboardStore((s) => s.widgets);

// ✅ 올바른 패턴 — useDashboardHydration으로 클라이언트 마운트 후 렌더
const { isHydrated } = useDashboardHydration();
if (!isHydrated) return <Skeleton />;
```

### Mantine v6 스타일 패턴

```typescript
// ❌ v7 패턴 — 이 프로젝트에서 사용 불가
import { MantineProvider } from "@mantine/core/styles";

// ✅ v6 패턴 — @emotion 기반
import { MantineProvider } from "@mantine/core";
import { createStyles } from "@mantine/core";
```

---

## 5. 참고 문서

프로젝트의 상세 가이드라인은 `docs/` 디렉토리에서 확인합니다.

- **아키텍처 결정 기록:** [`docs/architecture/`](docs/architecture/) — ADR 형식의 기술 의사결정 히스토리
- **코딩 표준:** [`docs/conventions/coding-standards.md`](docs/conventions/coding-standards.md) — 하네스 원칙 기반 코딩 규칙
- **PR 리뷰 체크리스트:** [`docs/evaluation/pr-review-checklist.md`](docs/evaluation/pr-review-checklist.md)
- **품질 게이트:** [`docs/evaluation/quality-gates.md`](docs/evaluation/quality-gates.md) — CI 자동화 기준
- **Tidying 가이드:** [`docs/conventions/suggest-tidyings.md`](docs/conventions/suggest-tidyings.md) — Kent Beck 기반 정돈 기법
- **알려진 함정:** [`docs/evaluation/known-pitfalls.md`](docs/evaluation/known-pitfalls.md) — 반복 실수 교정 패턴

### 커밋 컨벤션

- 기능: `feat: add credit payment flow`
- 수정: `fix: resolve 401 redirect loop`
- 정돈: `tidy: flatten conditional with guard clauses`
- 문서: `docs: update CLAUDE.md constraints`
- Tidying 커밋은 기능 커밋과 **반드시 분리** — 상세 기준은 [Tidying 가이드](docs/conventions/suggest-tidyings.md) 참조
