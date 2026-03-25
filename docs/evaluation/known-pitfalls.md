# 알려진 함정과 교정 패턴 (Known Pitfalls)

> 하네스 엔지니어링의 **교정(Correct)** 기둥에 해당하는 문서입니다.
> 프로젝트에서 반복적으로 발생한 실수와 그 해결 패턴을 축적합니다.
> 새로운 함정을 발견하면 이 문서에 추가하여 팀 전체의 학습 자산으로 만듭니다.

---

## Pitfall 001: react-grid-layout ESM/CJS 호환 이슈

**증상:** SSR 환경에서 `WidthProvider is not a function` 에러 발생

**원인:** `react-grid-layout`을 동적 import할 때 ESM과 CJS의 default export 처리가 다름

**교정:**
```typescript
// ❌ 잘못된 패턴
import { WidthProvider, Responsive } from "react-grid-layout";

// ✅ 올바른 패턴 — 동적 import + default 폴백
import("react-grid-layout").then((mod) => {
  const lib = mod.default ?? mod;
  return lib.WidthProvider(lib.Responsive);
});
```

**적용 위치:** `src/components/dashboard/DashboardLayout`

---

## Pitfall 002: 위젯 삭제 후 그리드 미반영

**증상:** 위젯을 삭제해도 화면에서 즉시 사라지지 않음

**원인:** react-grid-layout의 리렌더 트리거 부족, 삭제된 위젯의 레이아웃 데이터가 잔존

**교정:**
- 유효한 레이아웃만 필터링하는 `validLayouts` 계산 로직 추가
- `key={gridKey}` 패턴으로 레이아웃 변경 시 강제 리마운트

---

## Pitfall 003: 드래그 핸들과 클릭 이벤트 충돌

**증상:** 카드 헤더의 버튼을 클릭하면 드래그가 시작됨

**원인:** 헤더 영역 전체가 드래그 가능 영역으로 설정되어 인터랙티브 요소와 충돌

**교정:**
- `draggableHandle`: grip 아이콘 영역(`.drag-handle`)으로 한정
- `draggableCancel`: 버튼/아이콘 등 인터랙티브 선택자(`.no-drag`)로 드래그 비활성화

---

## Pitfall 004: Zustand 하이드레이션 불일치

**증상:** SSR 렌더와 클라이언트 렌더의 초기값이 달라 React 하이드레이션 경고 발생

**원인:** `persist` 미들웨어가 localStorage에서 복원한 값과 서버에서 렌더한 기본값이 다름

**교정:**
```typescript
// useDashboardHydration 훅으로 클라이언트 마운트 후에만 렌더
const { isHydrated } = useDashboardHydration();
if (!isHydrated) return <Skeleton />;
// isHydrated가 true인 후에만 Zustand store 값을 참조
```

---

## Pitfall 005: Dev 모드 DEV_SESSION_ID 만료

**증상:** 개발 서버에서 모든 API 호출이 401 반환, 콘솔에 "DEV_SESSION_ID expired" 에러

**원인:** `.env.local`의 `DEV_SESSION_ID` 값이 만료됨 (Gateway 세션 TTL 초과)

**교정:**
1. Gateway 관리 페이지 또는 브라우저 DevTools에서 새 SESSION ID 확보
2. `.env.local`의 `DEV_SESSION_ID` 값 업데이트
3. `pnpm dev` 재시작

---

## Pitfall 006: Mantine v6/v7 API 혼용

**증상:** 빌드 에러 또는 런타임에서 컴포넌트가 렌더되지 않음

**원인:** AI 코드 생성 도구나 웹 검색 결과에서 Mantine v7 코드가 제안되어 혼용됨

**교정:**
```typescript
// ❌ v7 패턴 — 이 프로젝트에서 사용 불가
import { MantineProvider } from "@mantine/core/styles";
import classes from "./Component.module.css";

// ✅ v6 패턴
import { MantineProvider, createStyles } from "@mantine/core";
const useStyles = createStyles((theme) => ({ ... }));
```

**주의:** Mantine v7은 CSS Modules 기반, v6은 @emotion 기반입니다. 두 패턴은 호환되지 않습니다.

---

## Pitfall 007: i18n 키 한쪽만 추가

**증상:** 특정 locale로 전환 시 번역 키가 그대로 노출됨 (예: `billing.creditBalance`)

**원인:** `ko/common.json`에만 키를 추가하고 `en/common.json`에 추가하지 않음 (또는 반대)

**교정:**
- 번역 키 추가 시 **반드시** 양쪽 파일을 동시에 수정
- CI에서 키 동기화 검증 스크립트 실행 (quality-gates.md Gate 2 참조)

---

## Pitfall 008: Git 추적 대상에 도구 설정 파일 포함

**증상:** `.cursor/`, `.taskmaster/`, `.playwright-mcp/` 등이 git status에 나타남

**원인:** 개발 도구가 생성한 설정 디렉토리가 `.gitignore`에 누락

**교정:**
- `.gitignore`에 도구 디렉토리 추가
- 실험적 파일은 `.git/info/exclude`에 추가하여 로컬에서만 무시
- 특수문자 경로(`[...]`)는 쉘 확장을 피하기 위해 따옴표로 감싸서 사용

---

## 새 함정 추가 가이드

새로운 함정을 발견하면 아래 템플릿으로 추가합니다:

```markdown
## Pitfall NNN: [간결한 제목]

**증상:** 어떤 현상이 관찰되었는가?

**원인:** 근본 원인은 무엇인가?

**교정:**
구체적인 해결 방법 (코드 예시 포함 권장)

**적용 위치:** (해당되는 경우) 관련 소스 파일 경로
```
