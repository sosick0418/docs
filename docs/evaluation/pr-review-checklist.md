# PR 리뷰 체크리스트

> 하네스 엔지니어링의 **검증(Verify) + 교정(Correct)** 기둥에 해당하는 문서입니다.
> "추론 샌드위치(Reasoning Sandwich)" 패턴을 차용하여, 리뷰를 계획(Plan) → 실행(Execute) → 재검토(Self-Verify) 단계로 구조화합니다.

## 사용 방법

PR 리뷰어는 아래 체크리스트를 PR 코멘트에 복사하여 사용합니다.
모든 항목이 통과되어야 머지할 수 있습니다. 해당 없는 항목은 `N/A`로 표시합니다.

---

## Phase 1: 계획 (Plan) — PR 범위 파악

리뷰를 시작하기 전에 먼저 변경의 전체 범위를 파악합니다.

- [ ] **변경 유형 식별:** feat / fix / tidy / refactor / docs / chore
- [ ] **영향 범위 확인:** 이 PR이 영향을 미치는 페이지/컴포넌트 목록을 파악했다
- [ ] **Tidying 분리 확인:** 동작 변경과 코드 정돈이 같은 PR에 섞여 있지 않다

## Phase 2: 실행 (Execute) — 항목별 검증

### 2-1. 제약(Constrain) 준수

- [ ] Mantine v6 API만 사용 (v7 패턴 없음)
- [ ] 모든 API 호출이 `fetchWithAuth` 또는 Refine data provider 경유
- [ ] API URL에 하드코딩된 주소가 없음 (`NEXT_PUBLIC_BASE_API_URL` 사용)
- [ ] Spring 스타일 페이지네이션 (`page`, `size`, `sort`) 준수
- [ ] PII/시크릿이 `console.log`, 코멘트, 코드에 노출되지 않음
- [ ] 클라이언트 전용 코드에 `"use client"` 디렉티브가 선언됨

### 2-2. 정보 정합성(Inform) 검증

- [ ] 새 컴포넌트가 기존 아키텍처 패턴(PascalCase 폴더, index.tsx export)을 따름
- [ ] 새 타입이 `src/types/`에 적절한 도메인 파일로 분리됨
- [ ] Zustand store 변경 시 `persist` 미들웨어가 유지됨
- [ ] 환경변수 추가 시 모든 `.env.*` 파일에 반영됨 (또는 선택적 적용이 문서화됨)

### 2-3. i18n 완결성

- [ ] UI에 표시되는 새 텍스트가 모두 `next-intl` 키로 처리됨
- [ ] `ko/common.json`과 `en/common.json` 양쪽에 새 키가 존재
- [ ] 번역 키에 빈 문자열(`""`)이 없음

### 2-4. UI/UX 품질

- [ ] 반응형 동작 확인 (데스크톱, 태블릿, 모바일)
- [ ] SSR 하이드레이션 불일치 경고가 없음
- [ ] 대시보드 위젯 변경 시: 타입 등록, 렌더러 매핑, 기본 레이아웃 설정이 모두 업데이트됨
- [ ] 접근성 기본 사항: 인터랙티브 요소에 적절한 `aria-label` 또는 의미있는 텍스트

### 2-5. 에러 처리

- [ ] API 에러(401, 403, 400/422, 500)에 대한 적절한 처리가 구현됨
- [ ] 로딩 상태와 빈 상태(empty state)가 처리됨
- [ ] Mantine notification을 통한 사용자 피드백이 적절함

## Phase 3: 재검토 (Self-Verify) — 종합 판단

리뷰 항목을 모두 확인한 후, 전체적인 맥락에서 재검토합니다.

- [ ] **회귀 위험:** 이 변경이 기존 기능을 깨뜨릴 가능성은 낮다고 판단
- [ ] **성능 영향:** 불필요한 리렌더링이나 과도한 API 호출이 추가되지 않았다
- [ ] **known-pitfalls 해당 여부:** [알려진 함정](known-pitfalls.md)에 해당하는 패턴이 이 PR에 없다
- [ ] **교정 기록:** 리뷰 중 발견한 새로운 함정이 있다면 known-pitfalls.md에 추가할 이슈를 생성했다

---

## 리뷰 결과 템플릿

```markdown
## PR Review

**유형:** feat / fix / tidy / refactor
**영향 범위:** [영향받는 페이지/컴포넌트]

### 결과: ✅ Approve / 🔄 Request Changes / 💬 Comment

### 특이사항
- (리뷰 중 발견한 사항 기록)

### 교정 제안
- (known-pitfalls에 추가할 패턴이 있으면 기록)
```
