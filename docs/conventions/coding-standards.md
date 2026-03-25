# 코딩 표준 (Coding Standards)

> 하네스 엔지니어링의 **제약(Constrain)** 기둥에 해당하는 문서입니다.
> "속성 평가(Property Evals)" 관점에서, 코드가 시스템의 불변값을 충족하는지 검증하는 결정론적 가드레일을 정의합니다.

## 1. 파일 구조 및 명명 규칙

### 컴포넌트

- **폴더명:** PascalCase — `src/components/MyComponent/`
- **진입점:** `index.tsx`가 기본 export
- **하위 파일:** 컴포넌트 내부에서만 사용되는 헬퍼는 같은 폴더에 배치

```
src/components/CreditPayment/
├── index.tsx           # 메인 컴포넌트 (default export)
├── PaymentForm.tsx     # 내부 서브 컴포넌트
└── useCreditPayment.ts # 컴포넌트 전용 훅 (필요 시)
```

### 훅 (Hooks)

- **파일명:** `use` prefix + camelCase — `useBilling.ts`, `useDashboardConfig.ts`
- **위치:** 범용 훅은 `src/hooks/`, 컴포넌트 전용 훅은 해당 컴포넌트 폴더 내부
- **API 데이터 훅:** `src/hooks/api/` 하위에 배치

### 타입 정의

- **위치:** `src/types/` 폴더에 도메인별 파일 분리
- **명명:** `{도메인}.ts` — `user.ts`, `billing.ts`, `dashboard.ts`
- **interface 우선:** 확장 가능성이 있는 객체 타입은 `interface`, 유니온/리터럴은 `type`

### Zustand Store

- **파일명:** `{도메인}Store.ts` — `dashboardStore.ts`, `userStore.ts`
- **위치:** `src/stores/`
- **persist 미들웨어:** localStorage 연동이 필요한 store는 반드시 `persist` 미들웨어 사용
- **하이드레이션:** SSR 환경에서는 `useDashboardHydration` 같은 하이드레이션 훅과 함께 사용

## 2. 데이터 통신 패턴

### API 호출 계층

```
fetchWithAuth (최상위 — 401 처리 + 로그인 리다이렉트)
  └── fetchGatewayWithSilentRefresh (401 → silent refresh → 1회 재시도)
        └── fetchGateway (BFF/Dev 모드 분기)
              └── fetch (네이티브)
```

- 일반 데이터 조회/변경: `fetchWithAuth` 사용
- 인증 상태 확인(authProvider): `fetchGateway` 사용 (리다이렉트 없이 응답만 확인)
- Refine CRUD: data provider가 내부적으로 `fetchWithAuth`를 래핑

### 페이지네이션

Spring Boot 백엔드와의 인터페이스 규약:

```typescript
// 요청 파라미터
{
  page: 0,        // 0-based index
  size: 20,       // 페이지당 항목 수
  sort: "createdDate,desc"  // 필드명,방향
}

// 응답 구조
{
  content: T[],
  totalElements: number,
  totalPages: number,
  number: number,  // 현재 페이지 (0-based)
  size: number
}
```

### 에러 처리 원칙

- 401 Unauthorized: `fetchWithAuth`가 자동 처리 (silent refresh → 실패 시 로그인 리다이렉트)
- 403 Forbidden: 컴포넌트 레벨에서 권한 부족 안내 표시
- 400/422: 폼 유효성 에러 — `react-hook-form` 에러 상태에 매핑
- 500: Mantine notification으로 사용자에게 일반 에러 표시

## 3. UI/UX 패턴

### 스타일링 우선순위

1. **Mantine v6 컴포넌트 props** — `size`, `color`, `variant` 등 내장 속성 우선 사용
2. **Mantine `createStyles`** — 커스텀 스타일이 필요할 때 (Emotion 기반)
3. **Tailwind CSS 유틸리티** — 빠른 레이아웃 조정, 간격/크기 미세 조정

### 반응형 설계

- **대시보드 위젯:** `useElementBreakpoint` 훅으로 요소 단위 반응형 (뷰포트가 아닌 개별 요소의 크기 기준)
- **일반 페이지:** Mantine의 `useMediaQuery` 또는 Tailwind 브레이크포인트
- **테이블:** 모바일에서 컬럼 가시성 제어, `ScrollArea`에 `maxHeight` 적용

### 대시보드 위젯 추가 절차

새 위젯을 추가할 때의 필수 단계:

1. `src/types/dashboard.ts`의 `Widget.type` 유니온에 새 타입 추가
2. `src/components/dashboard/widgets/` 에 위젯 컴포넌트 생성
3. `src/components/dashboard/widgets/index.tsx` 의 렌더러 매핑에 등록
4. `src/stores/dashboardStore.ts`의 `DEFAULT_WIDGETS`, `DEFAULT_LAYOUTS`에 기본값 추가
5. `WidgetAddModal`에서 선택 가능하도록 항목 추가

## 4. i18n 운용 규칙

- 번역 키 구조: `도메인.키` 형식 — `sidebar.dashboard`, `billing.creditBalance`
- 새 키 추가 시 **반드시** `src/locales/ko/common.json`과 `src/locales/en/common.json` 동시 추가
- 긴 텍스트는 중첩 키로 관리: `dashboard.widgets.credits.description`
- 날짜/숫자 포맷: `date-fns` 또는 `dayjs`의 locale 설정 활용

## 5. Git 워크플로우

### 커밋 타입

| 접두사 | 용도 | 예시 |
|--------|------|------|
| `feat:` | 새 기능 | `feat: add credit payment flow` |
| `fix:` | 버그 수정 | `fix: resolve 401 redirect loop` |
| `tidy:` | 코드 정돈 (동작 불변) | `tidy: flatten conditional with guard clauses` |
| `docs:` | 문서 변경 | `docs: update CLAUDE.md constraints` |
| `refactor:` | 구조 변경 (동작 불변, tidy보다 큰 범위) | `refactor: extract billing hooks` |
| `style:` | 포맷팅 | `style: apply prettier` |
| `chore:` | 빌드/설정 | `chore: update dependencies` |

### Tidying 규칙 (Kent Beck "Tidy First?")

- 하루에 하나의 Tidying 커밋
- 기능 커밋과 **반드시 분리**
- "겸사겸사" 변경 금지
- 상세 기법: [suggest-tidyings.md](suggest-tidyings.md) 참조
