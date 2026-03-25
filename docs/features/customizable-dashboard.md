## 커스터마이즈 대시보드 구현 정리 (Grafana 스타일)

### 개요
- 목적: Next.js(App Router) + Refine + Mantine 환경에서 위젯을 자유롭게 추가/삭제, 드래그 이동, 리사이즈 가능한 Grafana 스타일 대시보드 구현
- 핵심 요구사항: SSR 호환, 반응형 최적화, 로컬 영속화(localStorage), 위젯 삭제/드래그 버그 해결, Git 추적 이슈 정리

### 기술 스택 및 주요 라이브러리
- Next.js 14(App Router), Refine, Mantine UI, Tailwind CSS
- Zustand(`src/stores`)로 상태관리 및 `persist` 기반 localStorage 연동
- `react-grid-layout`로 그리드 배치/드래그/리사이즈 구현(ESM/CJS 동적 import 처리)
- 사용자 훅: `useElementBreakpoint`(요소 단위 반응형), `useDashboardHydration`(클라이언트 하이드레이션 제어)

### 그리드 레이아웃 설계
- 기본: 12 컬럼, `rowHeight=30`, `margin=12`, 카드 최소 크기 `minW=2`, `minH=3`
- 리사이즈 핸들: 8방향(`['s','w','e','n','se','sw','ne','nw']`) 지원
- 드래그/리사이즈 시 Mantine Card 시각 품질: `radius="md"`, `shadow="sm"`
- 드래그 핸들/취소 선택자:
  - 핸들: 카드 헤더 내 grip 아이콘 영역(`.drag-handle`)
  - 취소: 버튼/아이콘 등 인터랙티브 요소(`.no-drag`, 버튼/액션 영역)로 드래그 비활성화

### SSR 호환 처리(react-grid-layout 동적 import)
- 문제: `WidthProvider is not a function` 오류 (ESM/CJS 상호 운용 이슈)
- 해결: 동적 import 시 `default` 폴백 고려
  - 안전 패턴(개념): `import('react-grid-layout').then((mod) => { const lib = mod.default ?? mod; return lib.WidthProvider(lib.Responsive); })`
- 결과: SSR 경고/에러 없이 클라이언트 하이드레이션 이후 정상 렌더

### 상태관리(Zustand)와 영속화(localStorage)
- 파일: `src/stores/dashboardStore.ts`
  - `Widget`/`LayoutItem` 인터페이스 정의(`x, y, w, h, minW, minH` 등)
  - 액션: 위젯 추가/삭제/업데이트, 레이아웃 변경
  - `persist` 미들웨어로 localStorage에 저장/복원
  - 기본 값: `DEFAULT_WIDGETS`, `DEFAULT_LAYOUTS`
- 하이드레이션: `useDashboardHydration`으로 최초 마운트 후 클라이언트에서만 그리드 렌더

### 컴포넌트 구조(주요 파일)
- 페이지 엔트리: `src/app/page.tsx` → `CustomizableDashboard` 렌더
- 래퍼: `src/components/dashboard/WidgetWrapper` — 공통 카드 UI, 타이틀/드래그 핸들/삭제 버튼, 내부 컨텐츠 `height: 100%`로 꽉 채움
- 레이아웃: `src/components/dashboard/DashboardLayout` — `ResponsiveGridLayout`(동적 import), 레이아웃/드래그/리사이즈 관리, `draggableCancel` 정교화, `key={gridKey}`로 변경 강제 리마운트
- 툴바: `src/components/dashboard/DashboardToolbar` — 편집 토글/위젯 추가/리셋
- 추가 모달: `src/components/dashboard/WidgetAddModal` — 위젯 선택/고유 ID 생성, `resources`/`organizations` 선택지 추가
- 위젯 레지스트리: `src/components/dashboard/widgets/index.tsx` — 타입별 위젯 매핑(`ApiKey`, `LaunchLab`, `Credits`, `Resources`, `Organizations` 등)

### 위젯별 반응형 설계
- 공통: 내부 컨텐츠가 카드 높이를 꽉 채우도록 Flex 레이아웃, `min-height: 0` + 스크롤 영역에 `overflow: auto`
- 요소 단위 브레이크포인트: `src/hooks/useElementBreakpoint.ts` — 요소의 `width/height` 관찰로 `xs, sm, md, lg, xl` 반환
- ApiKeyWidget
  - 카드 폭에 따라 패딩/텍스트/버튼 표시 최적화, 키 마스킹(`maskedShort`) 추가
- CreditsWidget
  - 배지 크기/설명 표시를 폭에 맞춰 조절(컴팩트 뷰에서 설명 숨김)
- LaunchLabWidget
  - 카드 폭과 `w`에 따라 1/2/3열 그리드, 설명 노출 규칙 조정(`w >= 3` 기준), 버튼/아이콘 배치
- JobsTable/ResourcesTable
  - `useMediaQuery` 기반 컬럼 가시성/패딩/폰트/페이지네이션 제어, 모바일 시 `ScrollArea`에 `maxHeight` 적용

### 발견된 이슈와 해결
1) `WidthProvider is not a function`
   - 원인: 동적 import 시 ESM/CJS 디폴트/네임드 정합성 문제
   - 조치: `mod.default ?? mod` 패턴으로 `Responsive/WidthProvider` 안전 접근

2) 위젯 삭제가 즉시 반영되지 않음
   - 원인: 그리드 리렌더 트리거 부족, 불일치 레이아웃 잔존
   - 조치: 유효 레이아웃만 필터링(`validLayouts`) + `key={gridKey}`로 레이아웃 변경 시 강제 리마운트

3) 드래그 핸들과 클릭 충돌
   - 원인: 헤더 영역 전체가 드래그 취소/허용 범위와 겹침
   - 조치: `draggableCancel`를 버튼/아이콘 등 인터랙티브 선택자로 한정, grip 아이콘(`.drag-handle`)에서는 정상 드래그

4) 리사이즈 핸들 제한으로 조작성 저하
   - 조치: 8방향 리사이즈로 복원(`se, sw, ne, nw` 포함)

5) Git 추적/되돌리기 이슈
   - `.cursor/`, `.taskmaster/`, `.playwright-mcp/`를 `.gitignore`에 추가하여 무시
   - 실험적 대시보드 파일들을 로컬 전용 `.git/info/exclude`에 추가하여 상태창에 노출 방지
   - 특수문자 경로(`[...]`)는 쉘 확장을 피하기 위해 따옴표로 감싸서 사용
   - `git stash -u`로 미추적 파일까지 포함, 특정 커밋 부분 되돌리기는 선택적 `revert`+`restore` 조합으로 처리

### 사용자 경험(UX) 규칙 재확인
- 자연스러운 드래그/리사이즈, 카드 충돌 없이 재배치
- 삭제 시 즉시 레이아웃에서 제거
- 새로고침 후 레이아웃/위젯 구성이 복원(localStorage)
- 위젯 내부는 축소/확대 시에도 가용 공간을 꽉 채움

### 향후 과제(Next)
- 서버 영속화 연계(Refine dataProvider로 사용자별 레이아웃 저장/로드)
- 더 세밀한 반응형 규칙(각 위젯의 column/row 단위 콘텐트 밀도 조정)
- 접근성/키보드 네비게이션(드래그 대체 조작)
- 대시보드 프리셋(템플릿) 저장/불러오기
- E2E 시나리오(Playwright)로 드래그/리사이즈/삭제/복원 검증

### 기본 프리셋 레이아웃 업데이트 (2025-10-01)
- 목적: 상단에 핵심 4개 위젯을 균등 배치(각 3칸), 하단에 Job Trend/Jobs Table을 2줄로 크게 배치
- 변경 파일: `src/stores/dashboardStore.ts` (`DEFAULT_LAYOUTS` 업데이트, 일부 위젯 `minW=3` 적용)

- 1행(각 3칸, 총 12칸)
  - `api-key-card` (x:0, y:0, w:3, h:6, minW:3, minH:3)
  - `credits-card` (x:3, y:0, w:3, h:6, minW:3, minH:3)
  - `plan-summary` (x:6, y:0, w:3, h:6, minW:3, minH:3)
  - `launch-lab` (x:9, y:0, w:3, h:6, minW:3, minH:3)

- 2행 이후(넓게 2줄)
  - `job-trend` (x:0, y:6, w:12, h:8, minW:6, minH:4)
  - `jobs-table` (x:0, y:14, w:12, h:10, minW:6, minH:6)

- 적용/유의 사항
  - 기존 브라우저에 저장된 로컬 레이아웃이 있는 경우, 기본 프리셋이 즉시 반영되지 않을 수 있습니다. 이때는 대시보드 툴바의 레이아웃 리셋 기능(또는 스토어의 `resetLayout`)을 사용해 초기 구성을 적용하세요.
  - 각 위젯의 최소 폭을 상단 4개는 `minW=3`으로 통일하여, 우측 4분할이 안정적으로 유지되도록 했습니다.
  - Job Trend/Jobs Table의 높이 비율(예: 8/10)은 요구에 맞춰 추가 조정 가능합니다.

### LaunchLab → 개발환경(Environments) 위젯 전환 (2025-10-01)
- 목적: 고정 3옵션 패널을 테넌트 별 JupyterLab(개발환경) 목록으로 전환
- 변경 사항
  - 위젯 타입 추가: `environments`
  - 파일: `src/components/dashboard/widgets/EnvironmentsWidget`
  - 기능: 보기 모드 토글(그리드/테이블), 자동 모드 선택(항목 수/너비 기반), Admin 전용 "환경 생성" 버튼 노출
  - 데이터: JupyterHub API 연동 전까지 목업 데이터 사용
  - 렌더러 매핑 업데이트: `widgets/index.tsx`에 `environments` 추가
  - 스토어 초기값 변경: `DEFAULT_WIDGETS`에서 `launch-lab` 항목을 `environments`로 전환, 제목을 "개발환경"으로 변경

- UI 가이드
  - 그리드(≤ 6개 또는 충분한 폭): 카드에 이름/상태/스펙/액션(Open/Start-Stop/Restart)
  - 테이블(많은 항목): Name/Status/Spec/URL/Actions, 페이지네이션 또는 스크롤
  - 반응형: `useElementBreakpoint`로 열수/텍스트 밀도 제어

- 후속 계획
  - JupyterHub API 스키마 정리 후 실제 데이터 연동
  - 권한에 따른 액션(Stop/Restart/Create) 보호 및 에러 핸들링 강화

### 파일 레퍼런스(주요 경로)
- 페이지: `src/app/page.tsx`
- 레이아웃: `src/components/dashboard/DashboardLayout`
- 위젯 래퍼: `src/components/dashboard/WidgetWrapper`
- 툴바/추가 모달: `src/components/dashboard/DashboardToolbar`, `src/components/dashboard/WidgetAddModal`
- 위젯: `src/components/dashboard/widgets/*`
- Zustand 스토어: `src/stores/dashboardStore.ts`
- 훅: `src/hooks/useElementBreakpoint.ts`, `src/hooks/useDashboardHydration.ts`


