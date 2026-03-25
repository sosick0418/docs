# 품질 게이트 (Quality Gates)

> 하네스 엔지니어링의 **검증(Verify)** 기둥에 해당하는 문서입니다.
> SDLC에 통합되어 자동화 가능한 품질 기준을 정의합니다.

## 1. 게이트 구조 개요

품질 게이트는 하네스 파이프라인의 4단계 평가와 대응합니다:

```
[1단계: Property Evals]  → 빌드 & 타입 체크 (결정론적, 자동)
[2단계: Component Evals] → 번들 분석 & i18n 동기화 (휴리스틱, 자동)
[3단계: Reasoning Check]  → PR 리뷰 (인간 + AI 보조)
[4단계: Calibration]     → QA 사이클 & 회고 (인간 판단)
```

## 2. 자동화 게이트 (CI에서 강제)

### Gate 1: 빌드 무결성

| 항목 | 기준 | 실패 시 |
|------|------|---------|
| TypeScript 컴파일 | 에러 0건 | PR 머지 차단 |
| ESLint | 에러 0건 (경고는 허용) | PR 머지 차단 |
| `pnpm build` | exit code 0 | PR 머지 차단 |

```bash
# CI 스크립트 예시
pnpm lint && pnpm build
```

### Gate 1.5: ESLint 하네스 규칙 (코드 레벨 가드레일)

`.eslintrc.json`에 하네스 원칙을 자동 강제하는 규칙이 설정되어 있습니다.

| 규칙 | 수준 | 강제하는 제약 |
|------|------|---------------|
| `no-restricted-imports` | error | axios 차단, Mantine v7 import 차단 |
| `prefer-const` | error | 재할당 없는 변수에 const 강제 |
| `no-console` | warn | console.log 사용 감지 (error/warn 허용) |
| `@typescript-eslint/no-explicit-any` | warn | any 타입 사용 점진적 제거 |
| `@typescript-eslint/naming-convention` | warn | 변수/타입/파라미터 네이밍 일관성 |
| `no-restricted-syntax` | warn | 하드코딩 URL 감지 |
| `complexity` | warn | 함수 순환 복잡도 15 이하 |
| `max-lines-per-function` | warn | TS 200줄 / TSX 300줄 이하 |
| `max-depth` | warn | 중첩 깊이 4 이하 |

**error 규칙:** 새 코드에서 즉시 위반하면 PR 머지 차단
**warn 규칙:** 기존 코드의 점진적 개선 유도, 신규 코드에서는 0건 목표

### Gate 2: i18n 키 동기화

한국어(`ko/common.json`)와 영어(`en/common.json`)의 키 집합이 정확히 일치해야 합니다.

검증 로직 (스크립트화 권장):
- `ko/common.json`의 모든 키가 `en/common.json`에 존재
- `en/common.json`의 모든 키가 `ko/common.json`에 존재
- 빈 문자열 값(`""`)이 없을 것

### Gate 3: 번들 사이즈 감시

`pnpm analyze`로 번들 구성을 확인합니다.

| 항목 | 임계치 | 비고 |
|------|--------|------|
| First Load JS | 이전 빌드 대비 +10% 이하 | 대폭 증가 시 원인 분석 필요 |
| 특정 청크 | 500KB 이하 | 거대 청크 발생 시 코드 스플리팅 검토 |

> **참고:** 현재는 `@next/bundle-analyzer` 기반 수동 확인 단계이며, CI 자동화는 단계적으로 도입합니다.

## 3. 수동 게이트 (PR 리뷰에서 확인)

### Gate 4: 속성 평가 체크리스트

PR 리뷰어가 확인하는 결정론적 속성입니다:

- **API 통신 규약:** `fetchWithAuth` 경유 여부, Spring 스타일 페이지네이션 준수
- **Mantine v6 호환:** v7 API 혼용 없음
- **보안:** PII/시크릿이 로그나 코드에 노출되지 않음
- **`"use client"` 디렉티브:** 클라이언트 전용 코드에 선언됨

### Gate 5: 기능 검증

- 반응형 동작 확인 (데스크톱, 태블릿, 모바일)
- SSR 하이드레이션 경고 없음
- Zustand persist store 변경 시 기존 localStorage 데이터 호환

## 4. 배포 환경별 체크

| 환경 | 게이트 | 통과 조건 |
|------|--------|-----------|
| Development | Gate 1-2 | 빌드 + i18n 동기화 |
| Testbed | Gate 1-5 | 전체 자동 + 수동 게이트 |
| Demo | Gate 1-5 + 스모크 테스트 | 핵심 플로우 수동 확인 |
| Production | 모든 게이트 + QA 승인 | 최종 인간 캘리브레이션 |

## 5. 평가 아티팩트 보존

CI/CD에서 생성되는 평가 아티팩트는 회귀 분석을 위해 보존합니다:

- **빌드 로그:** 컴파일 에러 및 경고 이력
- **번들 분석 리포트:** `pnpm analyze` 결과물
- **Lint 리포트:** ESLint 출력

> **장기 목표:** Evidently AI 같은 모니터링 도구를 연동하여, 릴리즈별 품질 지표를 대시보드로 시각화하고 회귀를 자동 감지하는 체계를 구축합니다.

## 6. 임계치 조정 프로세스

품질 게이트의 임계치는 고정값이 아닙니다. 하네스의 **교정(Correct)** 루프에 따라 주기적으로 재검토합니다:

1. **월간 회고:** 지난 한 달간 게이트를 통과했으나 프로덕션에서 문제가 발생한 케이스 분석
2. **임계치 조정:** 발견된 패턴에 따라 게이트 기준을 강화하거나 새 게이트 추가
3. **문서 업데이트:** 이 문서에 변경 사항을 반영하고, 변경 이유를 기록
