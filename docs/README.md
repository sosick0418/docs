# QuREKA Console 문서 가이드

> **하네스 엔지니어링 원칙에 따른 문서 체계**
>
> 이 문서 체계는 LLM 프로덕션 신뢰성 확보를 위한 4단계 평가 파이프라인 아키텍처를 프론트엔드 개발에 적용합니다.
> 각 문서는 하네스의 4대 기둥 — **제약(Constrain), 정보제공(Inform), 검증(Verify), 교정(Correct)** — 중 하나 이상에 대응합니다.

## 문서 구조

```
CLAUDE.md                          ← AI 에이전트용 하네스 (4단계 통합)
docs/
├── README.md                      ← 이 파일 (네비게이션 인덱스)
├── architecture/                  ← 정보제공(Inform)
│   ├── system-overview.md         시스템 전체 아키텍처
│   ├── adr-template.md            ADR 작성 템플릿
│   └── adr-001-bff-auth-pattern.md  BFF 인증 패턴 결정 기록
├── conventions/                   ← 제약(Constrain)
│   ├── coding-standards.md        코딩 표준 및 패턴 규칙
│   └── suggest-tidyings.md        Kent Beck "Tidy First?" 기반 정돈 가이드
└── evaluation/                    ← 검증(Verify) + 교정(Correct)
    ├── quality-gates.md           CI 품질 게이트 정의
    ├── pr-review-checklist.md     PR 리뷰 체크리스트
    └── known-pitfalls.md          알려진 함정과 교정 패턴
```

## 하네스 4단계 ↔ 문서 매핑

| 하네스 기둥 | 역할 | 대응 문서 |
|-------------|------|-----------|
| **1. 제약 (Constrain)** | 불변 규칙, 결정론적 가드레일 | CLAUDE.md §1, coding-standards.md |
| **2. 정보제공 (Inform)** | 아키텍처 컨텍스트, 의사결정 기록 | system-overview.md, ADR 시리즈 |
| **3. 검증 (Verify)** | 빌드 게이트, 리뷰 체크리스트 | quality-gates.md, pr-review-checklist.md |
| **4. 교정 (Correct)** | 실패 패턴 축적, 피드백 루프 | known-pitfalls.md, pr-review-checklist.md §3 |

## 대상별 읽기 가이드

### AI 코딩 에이전트 (Claude, Cursor 등)

1. **필수:** `CLAUDE.md` — 전체 하네스 규칙이 한 파일에 요약되어 있습니다
2. **참고:** `docs/evaluation/known-pitfalls.md` — 반복 실수 방지

### 신규 팀원

1. `docs/architecture/system-overview.md` — 시스템 전체 그림 파악
2. `docs/conventions/coding-standards.md` — 코딩 규칙 숙지
3. `docs/conventions/suggest-tidyings.md` — 커밋 문화 이해
4. `docs/evaluation/pr-review-checklist.md` — 리뷰 기준 확인

### PR 리뷰어

1. `docs/evaluation/pr-review-checklist.md` — 체크리스트 복사하여 사용
2. `docs/evaluation/known-pitfalls.md` — 함정 패턴 확인
3. `docs/evaluation/quality-gates.md` — 자동화 게이트 기준 참조

### 아키텍트 / 기술 의사결정자

1. `docs/architecture/adr-*` — 기존 의사결정 맥락 파악
2. `docs/architecture/adr-template.md` — 새 ADR 작성 시 사용
3. `docs/evaluation/quality-gates.md` — 임계치 조정 프로세스

## 문서 기여 가이드

### 새 문서 추가

- `architecture/`: 새 ADR 작성 시 `adr-template.md`를 복사하여 `adr-NNN-제목.md`로 생성
- `evaluation/known-pitfalls.md`: 새로운 함정 발견 시 문서 하단의 템플릿에 따라 추가

### 문서 변경 커밋

```
docs: add ADR-002 for dashboard state management
docs: update known-pitfalls with hydration issue
docs: revise quality-gates threshold for bundle size
```
